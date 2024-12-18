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

### Deploying the infrastructure for first-use

### Configuring the infrastructure


