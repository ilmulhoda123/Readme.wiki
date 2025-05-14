# Connect to Azure Account
Connect-AzAccount -ErrorAction Stop

# Get Azure Access Token
$token = (Get-AzAccessToken -ResourceUrl "https://management.azure.com").Token

# Initialize results array
$results = @()

function Get-WebApps {
    param(
        [string]$SubscriptionId,
        [string]$Token
    )
    $uri = "https://management.azure.com/subscriptions/$SubscriptionId/providers/Microsoft.Web/sites?api-version=2022-03-01"
    $allWebApps = @()
    
    do {
        $response = Invoke-RestMethod -Uri $uri -Method Get -Headers @{ 
            Authorization = "Bearer $Token"
        }
        $allWebApps += $response.value
        $uri = $response.nextLink
    } while ($uri)
    
    return $allWebApps
}

function Get-Slots {
    param(
        [object]$WebApp,
        [string]$SubscriptionId,
        [string]$Token
    )
    $resourceGroup = $WebApp.id.Split("/")[4]
    $appName = $WebApp.name
    $uri = "https://management.azure.com/subscriptions/$SubscriptionId/resourceGroups/$resourceGroup/providers/Microsoft.Web/sites/$appName/slots?api-version=2022-03-01"
    $allSlots = @()
    
    do {
        $response = Invoke-RestMethod -Uri $uri -Method Get -Headers @{ 
            Authorization = "Bearer $Token"
        }
        $allSlots += $response.value
        $uri = $response.nextLink
    } while ($uri)
    
    return $allSlots
}

function Process-WebApp {
    param(
        [object]$WebApp,
        [string]$SubscriptionName,
        [string]$SubscriptionId,
        [string]$DeploymentType
    )
    
    $resourceGroup = $WebApp.id.Split("/")[4]
    $appName = $WebApp.name
    $location = $WebApp.location
    $aspId = $WebApp.properties.serverFarmId

    # Get custom domains (excluding Azure default domains)
    $customDomains = $WebApp.properties.hostNames | Where-Object { 
        $_ -notmatch "\.azurewebsites\.net$" -and 
        $_ -notmatch "\.scm\.azurewebsites\.net$"
    }

    # If no custom domains, return a single record with empty domain fields
    if (-not $customDomains) {
        return [PSCustomObject]@{
            SubscriptionName     = $SubscriptionName
            SubscriptionId       = $SubscriptionId
            ResourceGroup        = $resourceGroup
            WebAppName           = $appName
            DeploymentType       = $DeploymentType
            Region               = $location
            AppServicePlanId     = $aspId
            CustomDomain         = $null
            BindingType          = $null
            SSLName              = $null
            SSLId                = $null
            SSLThumbprint        = $null
        }
    }

    # Process each custom domain
    foreach ($domain in $customDomains) {
        $sslState = $WebApp.properties.hostNameSslStates | Where-Object { $_.name -eq $domain }
        
        $output = [PSCustomObject]@{
            SubscriptionName     = $SubscriptionName
            SubscriptionId       = $SubscriptionId
            ResourceGroup        = $resourceGroup
            WebAppName           = $appName
            DeploymentType       = $DeploymentType
            Region               = $location
            AppServicePlanId     = $aspId
            CustomDomain         = $domain
            BindingType          = $sslState.sslState
            SSLName              = if ($sslState.certificateResourceId) { $sslState.certificateResourceId.Split('/')[-1] } else { $null }
            SSLId                = $sslState.certificateResourceId
            SSLThumbprint        = $sslState.thumbprint
        }
        
        # Add to results
        $output
    }
}

# Get all subscriptions
$subscriptions = Get-AzSubscription

foreach ($sub in $subscriptions) {
    try {
        Set-AzContext -Subscription $sub.Id | Out-Null
        $webApps = Get-WebApps -SubscriptionId $sub.Id -Token $token
        
        foreach ($webApp in $webApps) {
            # Process main webapp
            $results += Process-WebApp -WebApp $webApp `
                -SubscriptionName $sub.Name `
                -SubscriptionId $sub.Id `
                -DeploymentType "Main"

            # Get and process deployment slots
            $slots = Get-Slots -WebApp $webApp -SubscriptionId $sub.Id -Token $token
            foreach ($slot in $slots) {
                $results += Process-WebApp -WebApp $slot `
                    -SubscriptionName $sub.Name `
                    -SubscriptionId $sub.Id `
                    -DeploymentType "Slot"
            }
        }
    }
    catch {
        Write-Warning "Error processing subscription $($sub.Name): $_"
    }
}

# Export results to CSV
$results | Export-Csv -Path "WebApps_Details.csv" -NoTypeInformation
Write-Host "Export completed successfully. File saved as: WebApps_Details.csv"