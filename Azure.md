# Azure

## Setup
The Azure portal consists of a Resource Group for "GiEnJul", and this is currently part of Capgeminis Azure, but it should be transferred to the client.

### FrontEnd
The frontend is stored in the blob storage "gienjulteststorage" in the container $web. In that container the build files for the React App is present and the index.html is hosted on https://gienjulteststorage.z1.web.core.windows.net/

### BackEnd
The backend/api is its own *Appservice* called "gienjultestapi" and the build files from the dotnet core project is constantly running there.

## Pipeline
In the .github folder in this repo is 4 pipelines. These are made to implement continuous deployment and integration for both the frontend and backend. 

### CI
The CIs run every time someone makes a pull request going to master. It builds both the frontend and backend, runs their respective tests and if any of those fail, the test fails as well. It is used to ensure users doing code review on a PR makes a more knowing decision on whether the code actually works or not.

### CD
The deployment actions builds the necessary files for each application and deploys them unto Azure. The frontend deployment needs a shared access signature (SAS) URI that grants requested access to the resource group. At minimum it will need these:
1. Allowed services: Blob
2. Allowed resource types: all
3. Allowed permissions: all
4. Start and expiry date/time:
This URI should be saved as a secret and used directly in the pipeline, just like it is right now. 

More information on generating and using this token can be found [here](https://github.com/marketplace/actions/deploy-to-azure-storage)

### Onwards
   