# Power Automate flow for call transcription

This wiki shows you how to create the Power Automate flow to transcribe uploaded audio files from SharePoint from scratch. 

## Copy an existing version of this flow

To copy an existing version of this flow to utilise, use [this example](https://make.powerautomate.com/environments/002ca07f-1694-e29c-8a84-cca6966f39a3/flows/7fc10c21-43f4-4f93-a941-739ca1dc5ad9/details?v3=false). 

## Create the flow from scratch

1) Create new Automated flow. The trigger for this flow must be the SharePoint trigger of "When a file is created (properties only)". 
2) Select the SharePoint site, Library and Folder where audio files will be uploaded.
3) Use the SharePoint "Get file content using path" action as below, using the dynamic content of 'Full Path' from the trigger action.  
![image](https://github.com/user-attachments/assets/fc72f99e-55fe-4f82-8a11-c086572f3015)
4) Use the "List blobs (V2)" action as below. When you are asked to create the connection, use the API Key and Storage Account name which you have copied previously to establish the connection. Ensure that the correct folder is selected.  
![image](https://github.com/user-attachments/assets/5396c1b7-9bd5-4c95-b4a6-a82524770489)
5) Use the "Create blob (V2)" action as below. The Blob name should be the 'File name with extension' from the trigger, and Blob content should be 'File content' from the SharePoint "Get file content using path" action.  
![image](https://github.com/user-attachments/assets/29f38ce5-27f4-436f-9db4-cdf95bf8749d)
6) Initialise a new string variable with the name of 'locale' and set its value to 'en-us', as below.  
![image](https://github.com/user-attachments/assets/da3af94e-19d5-495b-b06d-69485f59a334)  
7) Initialise a new string variable with the name of 'containerName' and set its value to the expression of  
`split(outputs('Create_blob_(V2)')?['body/Path'], '/')[1]`

![image](https://github.com/user-attachments/assets/b19b07d2-3114-4139-85d9-66d0548f1aa2)

8) Add a Condition as below, using the Name value from the "Create blob (V2)" action. Ensure that this is set to 'OR'.
![image](https://github.com/user-attachments/assets/9cb5c7df-3a69-428e-9cd8-a5cccdb0ea15)

9) In the 'No' path, add a Terminate action which ends as Succeeded. 
10) In the 'Yes' path, use the "Create SAS URI by path (V2)" action as below. The Blob path should be set to the 'Path' from the "Create blob (V2) action". To follow the principles of least privilege, ensure that the Permissions dropdown is set to 'Read'.   
![image](https://github.com/user-attachments/assets/1f2aea43-988d-4fb0-8b23-bbd9fa441b35)  

11) Use the "Create transcription" action as below. The displayName should be the Name value from the "Create blob (V2)" action. The "contentsUrls Item - 1" should be the 'Web Url' content from the "Create SAS URI by path (V2)" action.  
![image](https://github.com/user-attachments/assets/7bde39a3-f2ea-490b-879e-4a1c1c178ca4)

12) Add a Do Until action as below. The Do Until condition should be edited in Advanced mode and the following expression used: `@or(equals(outputs('Get_transcriptions')?['body/status'], 'Succeeded'), equals(outputs('Get_transcriptions')?['body/status'], 'Failed'))`  Add a Delay action into the Do Until action and set this to 60 seconds. Add a "Get transcriptions" action and set this to the expression of `substring(outputs('Create_transcription')?['body/self'], add(lastIndexOf(outputs('Create_transcription')?['body/self'], '/'), 1))`
![image](https://github.com/user-attachments/assets/5e19a4d2-9604-4626-9776-50a8e35b303d)

13) Outside of the Do Until action, but still within the 'Yes' branch, add a "Get transcription list files" action and set the Id to the expression of `substring(outputs('Create_transcription')?['body/self'], add(lastIndexOf(outputs('Create_transcription')?['body/self'], '/'), 1))` as below  
![image](https://github.com/user-attachments/assets/39ca12f5-a37e-428b-8498-dbc3d1ff3d1d)

14) Create an 'Apply to each' action, using the 'values' dynamic content from the "Get transcription list files" action. 

15) Add a 'Switch' action, using the 'kind' from the 'Apply to each' action output.

16) For the first case, this should be equals "TranscriptionReport" and as the below. Use the HTTP action to issue a GET request using the 'contentUrl' dynamic content from the 'Apply to each' action output. Use the 'Create block blob (V2)' action to save the transcription report. The 'Specify folder path to upload' should be `concat(variables('containerName'),'/log')` and the 'Specify name of the blob to create' should be `concat(outputs('Create_blob_(V2)')?['body/Name'], '.txt')`. The 'Blob content' should be the body of the preceding HTTP request. This action saves the transcript as a text file.

![image](https://github.com/user-attachments/assets/f02c5fd6-a784-46d5-a974-820a9bdf3ea3)

17) For the second case, this should be equals "Transcription". Use a Condition to ensure that `outputs('Get_transcriptions')?['body/status']` is equal to 'Succeeded'. In the 'yes' branch, use the same actions as per step 16, but add on a Parse JSON with [this schema](https://github.com/DigPacksPhilMVP/CallTranscription/wiki/Parse-JSON-schema) from the HTTP request. Add an 'Apply to each' loop using `body('Parse_JSON_-_result')?['combinedRecognizedPhrases']`. Within this loop, use the 'Create block blob (V2)' action. The 'Specify folder path to upload' should be ` concat(variables('containerName'),'/trans')` and the 'Specify name of the blob to create' should be `concat(outputs('Create_blob_(V2)')?['body/Name'], '.txt')`. The 'Blob content' should be the 'display' dynamic content of this 'Apply to each' action. Finally, use the SharePoint 'Create file' action, using `concat(outputs('Create_blob_(V2)')?['body/Name'], '.txt')` for the name of the file, and the 'display' dynamic content of this 'Apply to each' action for the file content.

![image](https://github.com/user-attachments/assets/bb9a3236-878f-4e26-a928-f10c45926b9f)  
![image](https://github.com/user-attachments/assets/c8c65b93-5e9c-4192-a03d-4faf292d97b6)  

18) Outside of the 'Apply to each' referenced in step 14, add a 'Delete transcription' action and use the following expression `substring(outputs('Create_transcription')?['body/self'], add(lastIndexOf(outputs('Create_transcription')?['body/self'], '/'), 1))`. This action deletes the transcription from the Azure AI service, after it has been created on the storage account. 

![image](https://github.com/user-attachments/assets/e0302d7a-1ebe-42e2-99a8-6b7cde857336)


