# Call Transcription service

## Overview

This wiki lays out the solution architecture and design patterns utilised to achieve the automatic transcription of audio files (two-party telephone conversations), using the below infrastructure.

* Azure AI Speech - Standard tier
* Azure AI Language - Standard tier
* Azure Blob Storage - Standard tier
* Power Automate (Connectors: Azure Batch Speech-to-text [Standard], SharePoint [Standard], Blob Storage [Premium], Dataverse [Premium], Outlook 365 [Standard])

The deployment of the Azure services above is undertaken via infrastructure-as-code (IaC) using GitHub Actions, as opposed to manual creation of services within the Azure Portal. 


***


### GitHub Repository and Actions

The repository consists of the following folders and files:

**.github/workflows**  
This folder contains one .yml (YAML) file which is responsible for executing the deployment actions on Azure via GitHub Actions. This file is intentionally basic, as it's only purpose is to 'push' the latest code to Azure, but itself does not contain any solution elements or parameters.

**arm-templates**  
This folder contains six files which contain the configuration elements for the Azure AI Speech, Azure AI Language and Azure Blob Storage account resources. Each resource requires two files; a .json which contains the ARM deployment code for the particular service, and a parameters.json which contains the unique elements of configuration for that resource (e.g. name, pricing tier etc). 

**README.md**  
This is the file you are currently reading, which details the solution. 


***


### GitHub repo actions (pre-requisites)
Always clone this repository for each deployment, and update your cloned version for each customer deployment. **Do not deploy from this master repo**.

To deploy this solution for the first time, you must first have access to the Azure tenant and subscription to where the resources are to be deployed. You must be an Owner of the Subscription to be able to create the Service Principal.

You can then undertake the below process which creates a Service Principal. This Service Principal is then used in the YAML to access Azure and provision the relevant resources. 

1) Navigate to Azure Portal in your browser. Obtain the Subscription ID to where your resources will be deployed. 
2) Open Azure CLI ('Cloud Shell') and, if asked, select PowerShell as your runtime. You do not require a storage account so this can be ignored. Wait until your cloud shell instance has been provisioned on the lower part of the screen and is awaiting your input. 
3) Copy and paste the below, updating the placeholder with your Subscription ID, and hit Enter. This command creates the required Service Principal with the Contributor role at the Subscription level.  
`az ad sp create-for-rbac --name "github-actions-sp" --role Contributor --scopes /subscriptions/{your Subscription ID} --sdk-auth`
4) After this has been executed, you will have a JSON object returned in the terminal. Copy this entire object.
5) In your cloned GitHub repository, click Settings > Secrets and Variables > Actions > edit 'AZURE_CREDENTIALS'.
6) Overtype the current value with your copied JSON object and Save.
7) Edit 'AZURE_SUBSCRIPTION_ID' and paste the Subscription ID, and Save.

Your GitHub repository set up is now complete to move forwards.


***


## Deploying the infrastructure for first-use

The deployment of the infrastructure is straightforward, but detailed information is provided here for users who may not be familiar with IaC or Visual Studio Code. 

1) On your local machine, create a new folder wherever you like and call it "CallTranscription".
2) Open Visual Studio Code. If you do not have it installed, you can download it from [here.](https://code.visualstudio.com/) 
3) From the initial welcome screen, click 'Clone Git Repository'. This is to clone the GitHub repository to your local machine. You will be asked to sign into GitHub so follow the on-screen process to do this.
4) Click 'Clone from GitHub' and select your cloned GitHub repository for this solution. **Do not select this master repository**.
5) Locate the folder you created in step 1 on your local machine, and click 'Select as Repository Destination'.
6) When asked if you would like to open the repository, click Open. 

You should now see the folder structure containing the .yml and .json files.

### Configuring the infrastructure

Firstly, we need to amend the destination in the parameters.json files.

1) Open language-service.parameters.json.
2) On line 6, change the value to "ls-" followed by today's date as ddMMyyhhMM (e.g. ls-1812241042). This will be the Name of the Language Service resource.
3) On line 9, the default region for all services is UK South. It is not recommended that you change the region, but information on how to do this is given here.
4) On line 15, the default value for the Resource Group name is 'rg-calltranscription'. It is not recommended that you change the Resource Group name, but information on how to do this is given here. 
5) On line 18, change the Subscription ID in this string to the Subscription ID for where the resources will be deployed.

Save your changes using `Ctrl + S`  

Repeat the above process for the files; speech-service.parameters.json and storage-account.parameters.json. Ensure that you save the files when you have made any changes. If you have changed the Resource Group name for any service, you need to ensure that this is also reflected in the deploy-to-azure.yml file in the appropriate places.

### Commit and push your changes to GitHub

When you have made the changes to the parameters.json files, you are ready to commit your changes, push them to your cloned GitHub repository and deploy the services to Azure. 

1) In Visual Studio Code, select the 'Source Control' pane.
2) Click 'Commit'.
3) You will be shown a window with green text, and the cursor awaiting your input. You must type here some wording as to what the Commit is for. This could be, for example, "Initial deployment". Once you have entered your wording, click the tick icon in the top right hand side of the window. 
4) If you see a pop-up asking "Do you want to save the changes you made to COMMIT_EDITMSG?", click Save.
5) In the Source Control panel on the left-hand side, you will now see a button called 'Sync Changes'. Click this button to commit your changes to GitHub. When you click this button, the deployment of the Azure resources will begin immediately via GitHub Actions. 
6) In your cloned GitHub repository in your browser, click 'Actions' from the toolbar. You will see that a GitHub Action workflow has been started. You can click the workflow run itself to watch the deployment process. The initial deployment may take a few minutes to complete.
7) When all steps in the workflow have compeleted, your Azure resources of Azure AI Speech, Azure AI Language and Blob Storage Account have been successfully provisioned in your Azure Resource Group. 

To validate the deployment, navigate to the Resource Group in Azure Portal. You should see the three resources.


***


### Providing access to the resources

In order for the resources to communicate with the Blob Storage account using their Managed Identities, and for the initial set up of the containers in the storage account, follow the below steps:

#### Give yourself access to initially set up the Storage Account

1) Navigate to the Blob Storage account in Azure Portal.
2) Click the 'Access Control (IAM)' blade, and select 'Add' > 'Add role assignment' from the toolbar. 
3) Select the 'Storage Blob Data _Owner_' role and click 'Members'.
4) Ensure that "User, group, or service principal" is selected, and click '+ Select members'.
5) Search for and select yourself.
6) Click 'Review + Assign' to complete this process.

You now have the Storage Blob Data Owner role.

#### Give the Managed Identities access to the Blob Storage Account

1) Navigate to the Blob Storage account in Azure Portal.
2) Click the 'Access Control (IAM)' blade, and select 'Add' > 'Add role assignment' from the toolbar. 
3) Select the 'Storage Blob Data _Contributor_' role and click 'Members'.
4) Ensure that "Managed identity" is selected, and click '+ Select members'.
5) Ensure the correct subscription is selected, and then select the Language service in the 'Managed Identity' dropdown.
6) Select the Managed Identity object, and click 'Select'.
7) Repeat step 5 and 6 again for the 'Speech service' Managed Identity.
8) Click 'Review + Assign' to complete this process.

The Managed Identities of the Speech and Language services now have the Storage Blob Data Contributor role. 


***


## Create a container in the Storage Account

1) In the Blob Storage Account, click the 'Data Storage' blade and click 'Containers'.
2) Click '+ Container' from the toolbar. Give the container a name (for example, the company name) and click 'Create'.

***
**This completes the infrastructure deployment for the required services.**

## Keys and names to copy

Access keys will be required to access the Azure resources from Power Automate. 

1) In Azure Portal, navigate to the Speech Service. Copy it's name (e.g. ss-1812240914). In the Resource Management blade, click 'Keys and Endpoint'.
2) Copy one of the keys and paste it, along with the name, into Notepad temporarily.
3) Navigate to the Language Service. Copy it's endpoint (e.g. https://ls-1812240914.cognitiveservices.azure.com/). In the Resource Management blade, click 'Keys and Endpoint', copy one of the keys and paste it, along with the endpoint, into Notepad temporarily.


***


We shall now [create the Power Automate flow](https://github.com/DigPacksPhilMVP/CallTranscription/wiki/Call-Transcription-%E2%80%90-Power-Automate-flow) to complete the solution.
