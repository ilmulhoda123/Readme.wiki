# Import Azure PowerShell modules
Import-Module Az.KeyVault
Import-Module Az.Resources

# Login to Azure
Connect-AzAccount

# Read Key Vault details from CSV
$keyVaults = Import-Csv -Path "input.csv"

# Initialize output array
$output = @()

foreach ($keyVault in $keyVaults) {
    $keyVaultName = $keyVault.KeyVaultName
    $resourceGroupName = $keyVault.ResourceGroupName
    
    try {
        # Get Key Vault access policies
        $accessPolicies = Get-AzKeyVaultAccessPolicy -VaultName $keyVaultName -ResourceGroupName $resourceGroupName
        
        foreach ($accessPolicy in $accessPolicies) {
            $outputObject = [PSCustomObject]@{
                KeyVaultName        = $keyVaultName
                ResourceGroupName   = $resourceGroupName
                ObjectId            = $accessPolicy.ObjectId
                KeyPermissions      = $accessPolicy.PermissionsToKeys -join ","
                SecretPermissions   = $accessPolicy.PermissionsToSecrets -join ","
                CertificatePermissions = $accessPolicy.PermissionsToCertificates -join ","
            }
            $output += $outputObject
        }
    } catch {
        Write-Host "Error processing Key Vault $keyVaultName : $($Error[0].Message)"
    }
}

# Export output to CSV
$output | Export-Csv -Path "access_policies.csv" -NoTypeInformation



####################
# Import Azure PowerShell modules
Import-Module Az.KeyVault
Import-Module Az.Resources

# Login to Azure
Connect-AzAccount

# Read Key Vault details from CSV
$keyVaults = Import-Csv -Path "input.csv"

# Initialize output array
$output = @()

foreach ($keyVault in $keyVaults) {
    $keyVaultName = $keyVault.KeyVaultName
    $resourceGroupName = $keyVault.ResourceGroupName
    
    try {
        # Get Key Vault network configuration
        $networkConfig = Get-AzKeyVault -VaultName $keyVaultName -ResourceGroupName $resourceGroupName
        
        foreach ($ipRule in $networkConfig.NetworkAcls.IpRules) {
            $outputObject = [PSCustomObject]@{
                KeyVaultName        = $keyVaultName
                ResourceGroupName   = $resourceGroupName
                Type                = "IP Rule"
                Value               = $ipRule.Value
            }
            $output += $outputObject
        }
        
        foreach ($vnetRule in $networkConfig.NetworkAcls.VirtualNetworkRules) {
            $vnet = Get-AzVirtualNetwork -ResourceId $vnetRule.id
            $subnet = Get-AzVirtualNetworkSubnetConfig -VirtualNetwork $vnet -Name $vnetRule.id.Split("/")[-1]
            
            $outputObject = [PSCustomObject]@{
                KeyVaultName        = $keyVaultName
                ResourceGroupName   = $resourceGroupName
                Type                = "Virtual Network Rule"
                VirtualNetworkName  = $vnet.Name
                SubnetName          = $subnet.Name
                AddressPrefix       = $subnet.AddressPrefix -join ","
            }
            $output += $outputObject
        }
    } catch {
        Write-Host "Error processing Key Vault $keyVaultName : $($Error[0].Message)"
    }
}

# Export output to CSV
$output | Export-Csv -Path "networking_details.csv" -NoTypeInformation


https://bookmyseat.ltimindtree.com/ui/employee/seatinfo?buildingcode=B0029&floor=17&seatno=KOL-MER-17F-B115&p=aaaaaaaaaa