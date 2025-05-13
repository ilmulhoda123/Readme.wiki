Welcome to the Readme wiki!

# Connect to Azure
Connect-AzAccount

# Get all subscriptions
$subscriptions = Get-AzSubscription
$results = @()

foreach ($sub in $subscriptions) {
    # Set subscription context
    Set-AzContext -Subscription $sub.Id | Out-Null
    
    # Get access token
    $token = (Get-AzAccessToken -ResourceUrl "https://management.azure.com").Token
    $headers = @{
        Authorization = "Bearer $token"
        'Content-Type' = 'application/json'
    }

    # Get all web apps in the subscription
    $webAppsUri = "https://management.azure.com/subscriptions/$($sub.Id)/providers/Microsoft.Web/sites?api-version=2022-03-01"
    $webAppsResponse = Invoke-RestMethod -Uri $webAppsUri -Method Get -Headers $headers
    $webApps = $webAppsResponse.value
    
    # Paginate through results if necessary
    while ($webAppsResponse.nextLink) {
        $webAppsResponse = Invoke-RestMethod -Uri $webAppsResponse.nextLink -Method Get -Headers $headers
        $webApps += $webAppsResponse.value
    }

    foreach ($webApp in $webApps) {
        # Process main web app
        $webAppDetails = Invoke-RestMethod -Uri $webApp.id -Method Get -Headers $headers
        $results += ProcessWebApp -WebApp $webAppDetails -Subscription $sub -DeploymentType "Main"

        # Get deployment slots
        $slotsUri = "$($webApp.id)/slots?api-version=2022-03-01"
        try {
            $slotsResponse = Invoke-RestMethod -Uri $slotsUri -Method Get -Headers $headers
            $slots = $slotsResponse.value
            
            # Paginate through slots if necessary
            while ($slotsResponse.nextLink) {
                $slotsResponse = Invoke-RestMethod -Uri $slotsResponse.nextLink -Method Get -Headers $headers
                $slots += $slotsResponse.value
            }

            foreach ($slot in $slots) {
                $slotDetails = Invoke-RestMethod -Uri $slot.id -Method Get -Headers $headers
                $results += ProcessWebApp -WebApp $slotDetails -Subscription $sub -DeploymentType "Deployment Slot"
            }
        }
        catch {
            Write-Warning "No deployment slots found for $($webApp.name)"
        }
    }
}

# Process web app/slot data
function ProcessWebApp {
    param (
        $WebApp,
        $Subscription,
        $DeploymentType
    )

    # Initialize arrays for multiple values
    $customDomains = @()
    $bindingTypes = @()
    $sslNames = @()
    $sslIds = @()
    $thumbprints = @()

    # Process SSL bindings and custom domains
    foreach ($sslState in $WebApp.properties.hostNameSslStates) {
        if ($sslState.name -notmatch "\.azurewebsites\.net$" -and $sslState.name -notmatch "\.scm\.azurewebsites\.net$") {
            $customDomains += $sslState.name
            $bindingTypes += $sslState.sslState
            
            if ($sslState.certificateResourceId) {
                $sslNames += ($sslState.certificateResourceId -split '/')[-1]
                $sslIds += $sslState.certificateResourceId
            }
            else {
                $sslNames += ""
                $sslIds += ""
            }
            
            $thumbprints += $sslState.thumbprint
        }
    }

    # Create output object
    [PSCustomObject]@{
        'Subscription Name'        = $Subscription.Name
        'Subscription ID'          = $Subscription.Id
        'Resource Group'           = $WebApp.id.Split('/')[4]
        'WebApp Name'              = $WebApp.name
        'Deployment Type'          = $DeploymentType
        'Region'                   = $WebApp.location
        'App Service Plan ID'      = $WebApp.properties.serverFarmId
        'Custom Domains'           = ($customDomains -join ';')
        'Binding Type'             = ($bindingTypes -join ';')
        'SSL Certificate Name'     = ($sslNames -join ';')
        'SSL Certificate ID'       = ($sslIds -join ';')
        'SSL Thumbprint'           = ($thumbprints -join ';')
    }
}

# Export results to CSV
$results | Export-Csv -Path "WebApps_DeploymentSlots_Details.csv" -NoTypeInformation -Encoding UTF8
Write-Host "Export completed successfully!" -ForegroundColor Green