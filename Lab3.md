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

[Next -> Lab 4](https://github.com/OT-TRAINING/AzureBicep/wiki/Lab4)