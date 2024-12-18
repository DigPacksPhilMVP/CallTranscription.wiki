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

### Deploying the infrastructure for first-use

### Configuring the infrastructure


