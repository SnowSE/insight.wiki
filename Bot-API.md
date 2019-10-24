`

Install-Module -Name Az -AllowClobber -Scope CurrentUser


Connect-AzAccount


# Replace the following URL with a public GitHub repo URL
$gitrepo="https://github.com/SnowSE/insight"
$webappname="testinsight$(Get-Random)"
$location="West US"

# Create a resource group.
New-AzResourceGroup -Name TestInsightGroup -Location $location

# Create an App Service plan in Free tier.
New-AzAppServicePlan -Name $webappname -Location $location -ResourceGroupName TestInsightGroup -Tier Free

# Create a web app.
New-AzWebApp -Name $webappname -Location $location -AppServicePlan $webappname -ResourceGroupName TestInsightGroup

# Configure GitHub deployment from your GitHub repo and deploy once.
$PropertiesObject = @{
    repoUrl = "$gitrepo";
    branch = "master";
    isManualIntegration = "true";
}
Set-AzResource -PropertyObject $PropertiesObject -ResourceGroupName TestInsightGroup -ResourceType Microsoft.CognitiveServices -ResourceName $webappname/web -ApiVersion 2015-08-01 -Force`