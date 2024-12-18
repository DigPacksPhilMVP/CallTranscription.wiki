# Power Automate flow for call transcription

1) Create new Automated flow. The trigger for this flow must be the SharePoint trigger of "When a file is created (properties only)". 
2) Select the SharePoint site, Library and Folder where audio files will be uploaded.
3) Use the SharePoint "Get file content using path" action as below, using the dynamic content of 'Full Path' from the trigger action.  
![image](https://github.com/user-attachments/assets/fc72f99e-55fe-4f82-8a11-c086572f3015)
4) Use the "List blobs (V2)" action as below
![image](https://github.com/user-attachments/assets/5396c1b7-9bd5-4c95-b4a6-a82524770489)
