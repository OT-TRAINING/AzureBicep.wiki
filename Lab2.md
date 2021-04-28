
## Step 1: Create a Resource 

az group create --name ExampleGroup --location "Central US"

Step 2: Create a AEM template (Json)

vim vnet.json


```
{
    "$schema": "https://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {},
    "resources": [
        {
            "name": "MyVnet",
            "type": "Microsoft.Network/virtualNetworks",
            "location": "[resourceGroup().location]",
            "apiVersion": "2015-06-15",
            "dependsOn": [],
            "tags": {
                "displayName": "MyVnet"
            },
            "properties": {
                "addressSpace": {
                    "addressPrefixes": [
                        "[variables('MyVnetPrefix')]"
                    ]
                },
                "subnets": [
                    {
                        "name": "[variables('MyVnetSubnet1Name')]",
                        "properties": {
                            "addressPrefix": "[variables('MyVnetSubnet1Prefix')]"
                        }
                    },
                    {
                        "name": "[variables('MyVnetSubnet2Name')]",
                        "properties": {
                            "addressPrefix": "[variables('MyVnetSubnet2Prefix')]"
                        }
                    }
                ]
            }
        }
    ],
    "variables": {
        "MyVnetPrefix": "10.0.0.0/16",
        "MyVnetSubnet1Name": "Subnet-1",
        "MyVnetSubnet1Prefix": "10.0.0.0/24",
        "MyVnetSubnet2Name": "Subnet-2",
        "MyVnetSubnet2Prefix": "10.0.1.0/24"
    }
}

``` 
### Step 3: execute the Az CLI command 

 az deployment group create   --name ExampleDeployment   --resource-group ExampleGroup   --template-file vnet.json  

You should get output like this.

```

```