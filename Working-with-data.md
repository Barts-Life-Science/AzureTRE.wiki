# Working with data

There are two ways to get data into your workspace, and one way to get data out. Data can be provisioned as part of the workspace configuration, following approval by the DAC, or it can be imported/exported via the **Airlock** mechanism.

## Data provisioning via the DAC

**TBC** Something here about how the DAC pipeline pushes data into the workspace, where it lands, how the user finds it. Needs to cover both Linux and Windows clients.

## The Airlock mechanism

The Airlock metaphor captures the way users can import their own data into their workspace, or export it from it. There is no direct access to allow data to be moved into/out of the workspace storage, instead, someone must review the data in each case, and approve or deny the request.

## Importing data
For importing, the workflow looks like this:
* A researcher creates a request to import data,
* Then they upload their data to secure storage, as part of the request process,
* Then they submit the request.
* An **Airlock Manager**, who is appointed per project, will review the request, and approve or deny it.
* If approved, the researcher will then receive an email with a secure URL to allow them to retrieve data from the workspace, using a VM within the workspace.

### Creating an airlock request
As a pre-requisite, you need either to have the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed on your laptop, or to have the [Azure Storage Explorer](https://azure.microsoft.com/en-us/products/storage/storage-explorer) installed. This example shows the workflow using the Storage Explorer, using the CLI is more self-explanatory, assuming you're familiar with it.

In your workspace, in the sidebar on the left, there's an **Airlock** button. Click that, and you'll see the Airlock landing page. In this example, there are no requests yet. Click the **New request** button to create one.
![20 Airlock landing page](https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/f590fd56-9e26-4580-b8d0-4b6ad99a5d65)
<br/>

Choose between an import request and an export request.
<br/>
![21 Airlock import-export](https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/8d2d8f2b-a563-43dd-a6b7-9b8ae677ae76)
<br/>

Give a name and a justification, then click **Create**, then confirm that you want to create the request.
![22 Airlock create form](https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/09c9859a-6728-4d9b-8170-ff95291f5a50)
<br/>

Once your request is created, you need to upload the data before you **submit** the request. A request can only contain a single file, so if you have multiple files, create a tar or zip of them, and upload that. There are two ways to upload, either using a **SAS URL**, or using the Azure CLI. This example uses the SAS URL.

At this point, if you click away from the form, it will disappear. In that case, refresh the Airlock landing page, and you'll see your request there, in **draft** form. Double-click on it, and the form will open again.
<br/>
![23 Airlock prepare for upload](https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/78539b36-1835-4a6c-b115-65adaaa20eac)
<br/>

![24 Import request approved](https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/01dfe44d-f1f2-4013-a320-41ae96aed12d)
<br/>

![25 Get SAS URL for import](https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/bacb2dc4-49ed-497c-9e5f-853764382704)

### Uploading data

### Retrieving the data in a workspace VM
