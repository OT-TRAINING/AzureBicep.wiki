
In this Lab we will be creating a Storage account using the ARM template.

## Step 1: Create a Resource Group

```
export rg="armdemorg"
az group create --name $rg --location "eastus"
```

Once the Resource group is created you should be able to see the output similar to the below screenshot:

![](https://github.com/OT-TRAINING/AzureBicep/blob/images/RG.png)

## Step 2: Create a ARM template for creating the storage account (It is more convenient to have the ARM template plugin installed in VS code)

In the storage.json file put the blow content

```
{
    "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "storageName": {
            "type": "string",
            "minLength": 3,
            "maxLength": 24,
            "defaultValue": "armstg001"
        },
        "storageSkus": {
            "type": "string",
            "allowedValues": [
                "Standard_LRS",
                "Standard_GRS",
                "Standard_RAGRS",
                "Standard_ZRS",
                "Premium_LRS",
                "Premium_ZRS",
                "Premium_GZRS",
                "Standard_RAGZRS"
            ]
        }
    },
    "functions": [],
    "variables": {},
    "resources": [
        {
            "name": "[parameters('storageName')]",
            "type": "Microsoft.Storage/storageAccounts",
            "apiVersion": "2019-06-01",
            "tags": {
                "displayName": "storageaccount1"
            },
            "location": "[resourceGroup().location]",
            "kind": "StorageV2",
            "sku": {
                "name": "[parameters('storageSkus')]",
                "tier": "Premium"
            }
        }
    ],
    "outputs": {}
}

``` 
### Step 3: Now we will deploy this template using the azure cli 

```
 az deployment group create --resource-group $rg --template-file storage.json  

```
Once the deployment is completed we should be able to see the storage account created in the specified resource group.

![](https://github.com/OT-TRAINING/AzureBicep/blob/images/storage_arm.png)


-------------------------------------------------------------------------------------------------------------------------------------------------------

# Create and deploy first Azure Resource using ARM template.

### Lets create a stoarge.json file in your workspace and after that we will deploy the azure storage account by using the Az CLI command-line.

vim storage.json

and paste the following syntax in stoarge.json file like this.

```
{
    "$schema": "https://schema.management.azure.com/schemas/2015-01-01/deploymentParameters.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "location": {
            "value": "eastus"
        },
        "storageAccountName": {
            "value": "aftab70"
        },
        "accountType": {
            "value": "Standard_LRS"
        },
        "kind": {
            "value": "StorageV2"
        },
        "accessTier": {
            "value": "Hot"
        },
        "minimumTlsVersion": {
            "value": "TLS1_2"
        },
        "supportsHttpsTrafficOnly": {
            "value": true
        },
        "allowBlobPublicAccess": {
            "value": true
        },
        "allowSharedKeyAccess": {
            "value": true
        },
        "networkAclsBypass": {
            "value": "AzureServices"
        },
        "networkAclsDefaultAction": {
            "value": "Allow"
        },
        "isContainerRestoreEnabled": {
            "value": false
        },
        "isBlobSoftDeleteEnabled": {
            "value": true
        },
        "blobSoftDeleteRetentionDays": {
            "value": 7
        },
        "changeFeed": {
            "value": false
        },
        "isVersioningEnabled": {
            "value": false
        },
        "isShareSoftDeleteEnabled": {
            "value": true
        },
        "shareSoftDeleteRetentionDays": {
            "value": 7
        }
    }
}
```



