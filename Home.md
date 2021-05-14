Welcome to the AzureBicep wiki!


# Installation of Azure CLI on Ubuntu Linux.

## Step 1: Create a Bash Script.

You need to create a bash script with named azcli.sh and paste the following command.

```
vim azcli.sh
```

Paste the following command.

```
#!/bin/bash

sudo apt-get update
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
sudo apt-get update
sudo apt-get install ca-certificates curl apt-transport-https lsb-release gnupg -y
curl -sL https://packages.microsoft.com/keys/microsoft.asc |
    gpg --dearmor |
    sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg > /dev/null

AZ_REPO=$(lsb_release -cs)
echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" |
    sudo tee /etc/apt/sources.list.d/azure-cli.list

sudo apt-get update
sudo apt-get install azure-cli
```

Save and exit from the text editor.

## Step 2: Update the Executable Permission

You need to update the required permission on the bash script, Use the following command for the same.

```
chmod +x azcli.sh
```

## Step 3: Install the AZ CLI 

You need to use the given command to install the Azure CLI  on Ubuntu machine.

```
sh azcli.sh 
```

## Step 4: Sign in to Azure with the Azure CLI

You need to connect az cli with Azure Cloud by using the given command.

```
az login 
```
**Note** - When you execute this command, Your machine's browser will open https://microsoft.com/devicelogin link and You will be asked for username and password to authenticate, In case if your are using remote machine So then you need to open the Azure Portal's [Device Auth](https://microsoft.com/devicelogin) manually in your machine's browser and authenticate your self, You will get your password in az login command output.   

If everything okay, So then you will get the Azure Account information like this.

```
  {
    "cloudName": "AzureCloud",
    "homeTenantId": "xxxxxxx-yyyyyyy-zzzzz-aaaaaaaaa",
    "id": "xxxxxxx-yyyyyyy-zzzzz-aaaaaaaaa",
    "isDefault": true,
    "managedByTenants": [],
    "name": "Pay-As-You-Go",
    "state": "Enabled",
    "tenantId": "xxxxxxx-yyyyyyy-zzzzz-aaaaaaaaa",
    "user": {
      "name": "someone@example.com",
      "type": "user"
    }
  }
]
```
Here we have completed our Az CLI installation and configuration on ubuntu Linux. 

Reference URL - https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt

---------------------------------------------------------------------------------------------------------------------------

# Installation process of Azure Bicep on Linux.

## Step 1: Create a Bicep Bash Script

Here we can use the bash script to install Azure Bicep on your ubuntu machine.

```
vim azure-bicep.sh
```

and Paste the following bash scripts in the azure-bicep.sh.

```
#!/bin/bash

sudo apt-get update
curl -Lo bicep.bin https://github.com/Azure/bicep/releases/latest/download/bicep-linux-x64
chmod +x ./bicep.bin
sudo mv ./bicep.bin /usr/local/bin/bicep
```

After that you need to save and exit from your text editor. 

## Step 2: Update Executable Permission.

Use the following command to give executable permission on azure-bicep.sh bash script.

```
chmod +x azure-bicep.sh 
```

## Step 3: Install Bicep 

Now we can execute the bash shell script to install Azure Bicep on ubuntu machine, Use the following command for the same.

```
sh azure-bicep.sh
```
## Step 4: Verify Bicep's Version

After that you need to verify the bicep's installed version by using the given command.

```
bicep --help
```
You should get output like this.

```
Bicep CLI version 0.3.255 (589f0375df)

Usage:
  bicep build [options] <file>
    Builds a .bicep file

    Arguments:
      <file>        The input file.

    Options:
      --outdir <dir>    Saves the output at the specified directory.
      --outfile <file>  Saves the output as the specified file path.
      --stdout          Prints the output to stdout.

    Examples:
      bicep build file.bicep
      bicep build file.bicep --stdout
      bicep build file.bicep --outdir dir1
      bicep build file.bicep --outfile file.json

  bicep decompile [options] <file>
    Attempts to decompile a template .json file to .bicep

    Arguments:
      <file>        The input file.

  bicep [options]
    Options:
      --version  -v   Shows bicep version information
      --help     -h   Shows this usage information
```
Here we have completed our Azure Bicep installation on ubuntu Linux.

--------------------------------------------------------------------------------------------------------------------------------

# Manual installation process of Azure Bicep on Window 10 using PowerShell.

## Step 1: Requirements to Install Azure AZ using PowerShell

PowerShell 7.x and later is the recommended version of PowerShell for use with the Azure Az PowerShell module on all platforms.

Lets verify your PowerShell version before starting the installation, Execute the following command to get version.

```
$PSVersionTable.PSVersion
```
You should get output like this.

```
Major  Minor  Patch  PreReleaseLabel BuildLabel
-----  -----  -----  --------------- ----------
7      1      3
```

## Step 2: Install Azure AZ 

You need to install Azure Az module to interact with Azure Cloud, Use the following command for the same.

```
Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force
```

## Step 3: Sign in

To start working with Azure PowerShell, sign in with your Azure credentials.

Note - When you execute this command, Your machine's browser will open https://microsoft.com/devicelogin link and You will be asked for username and password to authenticate, In case if your are using remote machine So then you need to open the Azure Portal's Device Auth manually in your machine's browser and authenticate your self, You will get your password in az login command output.

```
Connect-AzAccount
```
If you installed Azure AZ on your local window's machine So then your machine open the browser with https://microsoft.com/devicelogin and You need to enter your username and password to authenticate.

If you are using remote machine So in that case you need to user another command to authenticate your self with Azure cloud.

```
Connect-AzAccount -UseDeviceAuthentication
```

If everything is okay So then you will get command output like this.

```
Account                SubscriptionName       TenantId                             Environment
-------                ----------------       --------                             -----------
someone@exampe.com     Pay-As-You-Go          xxxx-yyxxxy-zxxxzz-xxzzzxx-yyyyy      AzureCloud

```
Here we have completed our Azure az installation and authentication process on PowerShell.

## Step 1: Install Bicep using PowerShell.

To install Azure Bicep using Powershell, You need to execute the below command on your PowerShell.

```
# Create the install folder
$installPath = "$env:USERPROFILE\.bicep"
$installDir = New-Item -ItemType Directory -Path $installPath -Force
$installDir.Attributes += 'Hidden'
# Fetch the latest Bicep CLI binary
(New-Object Net.WebClient).DownloadFile("https://github.com/Azure/bicep/releases/latest/download/bicep-win-x64.exe", "$installPath\bicep.exe")
# Add bicep to your PATH
$currentPath = (Get-Item -path "HKCU:\Environment" ).GetValue('Path', '', 'DoNotExpandEnvironmentNames')
if (-not $currentPath.Contains("%USERPROFILE%\.bicep")) { setx PATH ($currentPath + ";%USERPROFILE%\.bicep") }
if (-not $env:path.Contains($installPath)) { $env:path += ";$installPath" }

```
## Step 2: Verify the Bicep version

To get the Bicep version on your Window machine, You need to execute the following commnd.

```
bicep --help
```

You should get output like this.

```
Bicep CLI version 0.3.255 (589f0375df)

Usage:
  bicep build [options] <file>
    Builds a .bicep file

    Arguments:
      <file>        The input file.

    Options:
      --outdir <dir>    Saves the output at the specified directory.
      --outfile <file>  Saves the output as the specified file path.
      --stdout          Prints the output to stdout.

    Examples:
      bicep build file.bicep
      bicep build file.bicep --stdout
      bicep build file.bicep --outdir dir1
      bicep build file.bicep --outfile file.json

  bicep decompile [options] <file>
    Attempts to decompile a template .json file to .bicep

    Arguments:
      <file>        The input file.

  bicep [options]
    Options:
      --version  -v   Shows bicep version information
      --help     -h   Shows this usage information

```

Here we have installed Azure Az module and Bicep using PowerShell.

Reference URL - https://docs.microsoft.com/en-us/powershell/azure/install-az-ps?view=azps-5.8.0

[Next -> Lab 1](https://github.com/OT-TRAINING/AzureBicep/wiki/Lab1)

