# Azure Bicep with Parameter File

<p> Lets make Azure Bicep more interesting and meaningful to use in our infrastructure </p>

This time we will be creating one `parameter.json` file where we will define all our parameters those we want to use in our main file with name `*.bicep` file.

#### `parameter.json` file will look like below:

```bash
{
    "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "name": {
            "value": "bicepvnet"
        },
        "vnet_cidr": {
            "value": "10.0.0.0/16"
        }
    }
}
```
Now this is the time when we should call the values those we have defined in `parameter.json` file in our `main.bicep` file.

**Note: We have to define/call the parameters in this file using `param`**

#### `main.bicep` file will look like below:

```bash
// Calling Parameteres
// param <nameOfParameter> <typeOfParameter>
param name string
param vnet_cidr string

resource bicepvnet 'Microsoft.Network/virtualNetworks@2020-11-01' = {
  name: name
  location: resourceGroup().location
  properties: {
    addressSpace: {
      addressPrefixes:[
        vnet_cidr
      ]
    }
  }
}

// Define Output
output vnet_id string = bicepvnet.id
```
<p> Now we are set with everything now it's time to test if our code is working fine or not. </p>

<p> Use the below mentioned command to deploy the code </p>

```bash
az deployment group create \
  -g bicepdemo \
  -f main.bicep \
  --parameters parameter.json
```

<p> Everything should work fine and this is end of our lab. </p>

# Happy Learning



