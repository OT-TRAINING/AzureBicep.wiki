
In this Lab we will be creating a Storage account using the ARM template.

## Step 1: Create a Resource Group using ARM Template

```
export rg="armdemorg"
az group create --name $rg --location "eastus"
```

Once the Resource group is created you should be able to see the output similar to the below screenshot:

![](https://github.com/OT-TRAINING/AzureBicep/blob/images/RG.png)

## Step 2: Create a ARM template for creating the storage account (It is more convenient to have the ARM template plugin installed in VS code)

In the storage.json file put the blow content, Use the below command for the same.

```
vim storage.json
```
Paste the following ARM template deployment code like this. 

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

### Step 4: Verify the Resources 

Now you need to login in your Azure portal and verify the resource, which is deployed by ARM template, You should get output like this.

![](https://github.com/OT-TRAINING/AzureBicep/blob/images/azure_bicep_storage_account_creation.PNG)



### Step 5: Remove Deployed Resources 

Once we have verified the deployed resources, We need to delete the created resource group by using the given command.

```
az group delete --name armdemorg
```




-------------------------------------------------------------------------------------------------------------------------------------------------------

## Step 1: Create a Resource Group using Bicep

```
export rg="armdemorg"
az group create --name $rg --location "eastus"
```

Once the Resource group is created you should be able to see the output similar to the below screenshot:

![](https://github.com/OT-TRAINING/AzureBicep/blob/images/RG.png)

## Step 2: Create a Azure Bicep template for creating the storage account (It is more convenient to have the Bicep plugin installed in VS code)

In the storage.bicep file put the blow content, Use the below command for the same.
```
vim storage.bicep
```
Paste the following Bicep deployment code like this.

```
resource stg 'Microsoft.Storage/storageAccounts@2019-06-01' = {
  name: 'bicepstg001'  // must be globally unique
  location: 'eastus'
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
  }
}

``` 
### Step 3: Now we will deploy this template using the azure cli 

```
 az deployment group create --resource-group $rg --template-file storage.bicep 

```
Once the deployment is completed we should be able to see the storage account created in the specified resource group.

![](https://github.com/OT-TRAINING/AzureBicep/blob/images/storage_arm.png)

### Step 4: Verify the Resources 

Now you need to login in your Azure portal and verify the resource, which is deployed by ARM template, You should get output like this.

![](https://github.com/OT-TRAINING/AzureBicep/blob/images/azure_bicep_stoarage.PNG)

### Step 5: Remove Deployed Resources 

Once we have verified the deployed resources, We need to delete the created resource group by using the given command.

```
az group delete --name armdemorg
```