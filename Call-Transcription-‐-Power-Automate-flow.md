# Power Automate flow for call transcription

1) Create new Automated flow. The trigger for this flow must be the SharePoint trigger of "When a file is created (properties only)". 
2) Select the SharePoint site, Library and Folder where audio files will be uploaded.
3) Use the SharePoint "Get file content using path" action as below, using the dynamic content of 'Full Path' from the trigger action.  
![image](https://github.com/user-attachments/assets/fc72f99e-55fe-4f82-8a11-c086572f3015)
