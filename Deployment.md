## First thing first

### 👉 **Copy this repository** into your own account

> To Copy a GitHub repository click on the use this template button on the top right of the screen.

![Click on the button Use this template](https://user-images.githubusercontent.com/2404846/206488758-1b60c9f5-aad3-454e-be1d-5209b01da83e.png)

Provide a name. It can be anything, it just needs to be unique in your account (you can keep TinyBlazorAdmin if you want). Add a description it you want and click the button **Create repository from template**. 

![Give it a name description and click Create](https://user-images.githubusercontent.com/2404846/206489113-80f977fa-d3c8-4222-9ae5-354aad883a97.png)

After a few seconds, you should now be in your version of the TinyBlazorAdmin project. If you need more detail have a look to this GitHub doc: [Fork a repo](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/fork-a-repo).

> Make sure you are currently in YOUR GitHub repository.
>
>![This should be YOUR repo](https://user-images.githubusercontent.com/2404846/206489263-5296dde3-8619-4d53-aa5c-7dc59edc06bf.png)


## Deploy AzUrlShortener (the Backend)

This project is a frontend for [Azure Url Shortener](https://github.com/microsoft/AzUrlShortener). If it's not already done you will need to deploy this project in your Azure subscription. 

## Deploy TinyBlazorAdmin

There are many ways you could run Tiny Blazor Admin website. In this deployment, we will use the new [Azure Static Web App (SWA)](https://azure.microsoft.com/en-ca/services/app-service/static/?WT.mc_id=tinyblazoradmin-github-frbouche). 

Open Azure portal (portal.azure.com), open the **resource group** where you created the backend (ex: streamDemo is our case). Click the "**+**" and search **Static Web App**, and click the *Create* button. 

![Creating swa](https://user-images.githubusercontent.com/2404846/206490046-25035311-f954-4028-946d-96a22eae1a3f.png)


> Note: You will need to **Authorize Azure Static Web Apps**, to have access to _your_ GitHub repository (the one created when you forked the project). This is required because SWA uses GitHub Action to deploy.

![Creating swa part 2](https://user-images.githubusercontent.com/2404846/206490474-96d12878-cb43-406d-b2f1-50080e7effab.png)

Select your organization, repository and branch (ex: main).

![Creating swa part 3](https://user-images.githubusercontent.com/2404846/206797962-cb04afc1-5001-42b5-8715-4f03d62e0f7e.png)

Select **Blazor** as your *Build Presets*. The *App location* needs to be the location of the project file; in our case `src/admin`.  The Api is in the `src/api`. The *App artifact location* can be left to wwwroot. 

Once it's all filled, click the Review, and create button. 

This will create a continuous integration continuous deployment (CI-CD) on in your GitHub repository. You can see it in the tab **Actions**

![Github Action](https://user-images.githubusercontent.com/2404846/206798379-dc50c7e1-cf1b-43cd-8f99-bbd7696c2cdb.png)

It will take a few minutes to get deployed. When finished successfully, you will see a little green circle with a check mark in it.

## Configuration 

Let's add the connection to the Azure Storage table. In your AzUrlShortener resource group us look for the Azure storage starting by "urldata" and grab the connectionstring.

![get connectionstring](https://user-images.githubusercontent.com/2404846/206490941-f4aafcca-b7c4-46fc-b099-d784ca25cc07.png)


Now that we have the connectionstring, add it the application setting of the Azure static web App under the name `UlsDataStorage`.

![add UlsDataStorage application setting](https://user-images.githubusercontent.com/2404846/206491050-9a404039-25ee-46fb-b6d3-9a5931f3a7ec.png)

The TinyBlazorAdmin doesn't need to have a custom domain name. It's just a website that will be used internally. So, we can use the default URL provided by Azure Static Web App. However, to let it know what is the domain add another application setting named `customDomain`. This will be used in the copy button to quickly copy the short URL to the clipboard.

![add customDomain application setting](https://user-images.githubusercontent.com/2404846/206491320-36ad0789-999e-421f-a51c-f902ae4d5d6d.png)

⚠️ Don't forget to save by clicking the **Save** button, at the top of the page.

## Create Invite to add users to the Admin role

Users need to be part of the of the role **admin** (all lowercase). To add them you need to use the *Role management* interface from in the Azure portal.

From the [portal](https://portal.azure.com/), open your static web app and select the *Role management* from the left options list. From there click the Invite button make sure you type **admin** all lowercase without extra spaces in the Role field.

![Create invite](https://user-images.githubusercontent.com/2404846/206490753-2299d7e9-b828-465c-9a30-9a0d6870c7e3.png)

This will create an invite that you can share with the recipient. Once the invite is accepted, the name should be visible in the list.


## Try it!

Voila, the deployment is now completed. You can test it by creating a new short URL using the admin SWA. 

