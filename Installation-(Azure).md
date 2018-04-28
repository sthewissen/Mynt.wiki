The primary way to run the Mynt bot is by hosting it on Windows Azure. This is how it was originally designed to work but there are [other ways](https://github.com/sthewissen/Mynt/wiki/Installation-(Local)) to run it as well. This article describes setting up the bot to run on Windows Azure. If you don't have an Azure account yet, [create one for free now](https://azure.microsoft.com)!

![](https://github.com/sthewissen/Mynt/blob/master/img/azure_frontpage.png?raw=true)

# Installation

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

## Publishing Mynt to Azure

I'm no fan of letting people **right click > Publish** in Visual Studio, however it is one of the simpler methods of deploying an Azure Functions project. Simply login to your Azure subscription and select an existing Azure Functions app. Then the only thing that is left is to click **Publish**.

![](https://github.com/sthewissen/Mynt/blob/master/img/azure_vspublish.png?raw=true)

# Configuration
When running on Azure you do not have a configuration file at your disposal. In the project there is a `local.settings.json` file available that holds your settings but when deployed to Azure this file is no longer used. Instead the **Application Settings** part of the Azure Functions hub is used to store your settings. You can reach this by going to your _Azure Functions > Platform Features > Application Settings_.

![](https://raw.githubusercontent.com/sthewissen/Mynt/master/img/azure_appsettings.png)

## Adding settings
When you get to the application settings you see a list of current available settings. This is where you manually have to add the settings that you have set in your `local.settings.json`.

> Not all the settings you have in your `local.settings.json` need to be added here. You only need to specify the settings that you want to change from the default values provided in the Options classes throughout the project.

## Required settings

One setting that you have to add for the bot to work is the `BindingRedirects` setting. Set it to the following value:

```json
[ { "ShortName": "Newtonsoft.Json", "RedirectToVersion": "11.0.0.0", "PublicKeyToken": "30ad4fe6b2a6aeed" } ]
```

Another required setting is the `Exchange` you want to use. These have to be paired with the appropriate `ApiKey`, `ApiSecret` and `PassPhrase`. Set these to the values you received from the exchange you're using. Not all exchanges need a `PassPhrase`, so set it to a dummy value if you don't receive this from your exchange. The available exchanges are listed in the `Exchange` enumeration in the project.

![](https://raw.githubusercontent.com/sthewissen/Mynt/master/img/azure_settings2.png)