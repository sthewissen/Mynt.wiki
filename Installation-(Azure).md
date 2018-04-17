The primary way to run the Mynt bot is by hosting it on Windows Azure. This is how it was originally designed to work but there are [other ways](https://github.com/sthewissen/Mynt/wiki/Installation-(Local)) to run it as well. This article describes setting up the bot to run on Windows Azure. If you don't have an Azure account yet, [create one for free now](https://azure.microsoft.com)!

![](https://github.com/sthewissen/Mynt/blob/master/img/azure_frontpage.png?raw=true)

## Creating the Azure resources for Mynt

When your account is activated you can visit the [Azure Portal](https://portal.azure.com) and start using your subscription! To run the Mynt bot it is advised to run it in a **Resource Group**. This is a grouping that enables you to separate different things you're running in Azure into logical groups.

![](https://github.com/sthewissen/Mynt/blob/master/img/azure_createresourcegroup.png?raw=true)

To create a Resource Group you need to provide a **unique** name. You can also decide where in this big world we live in your bot is running. Pick a location that matches your actual location and create the resource group. 

![](https://github.com/sthewissen/Mynt/blob/master/img/azure_addcomponents.png?raw=true)

Next up we need to create a few additional things:

* A **Functions App** that will hold our Azure Functions code
* A **Storage Account** that will hold our logging and serve as a data storage for our trade data

Hit the add button in your Resource Group and add a **Functions App**. When creating the Functions App you are also able to create the Storage Account right there on the spot. The Service Plan you see in the screenshot above is also created as soon as you create a Functions App. This should be everything you need to set up on the Azure side of things.

![](https://github.com/sthewissen/Mynt/blob/master/img/azure_createfunctionsapp.png?raw=true)

## Configuring Mynt to use your Azure resources

> **Warning:** Configuration is currently being reworked to be able to dynamically set variables from the Azure Portal instead of hard-coding them in the Constants.cs file.

This is pretty simple. The only thing you need to do is to set the `TableStorageConnectionString` in the `Constants.cs` file. You can get this string from your **Storage Account** in Azure by clicking **Access Keys** and copying the first key in there.

![](https://github.com/sthewissen/Mynt/blob/master/img/azure_setting.png?raw=true)

## Publishing Mynt to Azure

I'm no fan of letting people **right click > Publish** in Visual Studio, however it is one of the simpler methods of deploying an Azure Functions project. Simply login to your Azure subscription and select an existing Azure Functions app. Then the only thing that is left is to click **Publish**.

![](https://github.com/sthewissen/Mynt/blob/master/img/azure_vspublish.png?raw=true)