# Introduction

SDE Administrators have to take care of a number of things:
* User and Project management
* Resource management in Azure
* Upgrades & security

## User and Project management
This consists of setting up project workspaces and assigning users to them. There are currently four workspace templates available:
* Unrestricted Workspace
* Airlock Import Review Workspace
* Base Workspace
* Base Workspace with ADF Connection

The **Unrestricted Workspace** has no firewall preventing it from accessing the internet. This is only for demonstration purposes, and should not be used for real data.

N.B. We will eventually remove this workspace, or otherwise limit access to it.

The **Airlock Import Review Workspace** is, as it's name implies, only used for reviewing data import/export requests, for all other workspaces. Nobody needs to access this workspace to carry out their work, not even the Airlock Manager who approves or rejects import/export requests. The workspace resources are handled entirely automatically in response to the import/export request workflows triggered in other workspaces.

Only one Airlock Import Review Workspace is needed per SDE.

The **Base Workspace** is the one most projects will need. This has all the functionality of the TRE accessible to it, and the only way to infiltrate or exfiltrate data is to use the airlock request mechanism.

The **Base Workspace with ADF Connection** is derived from the Base Workspace, but has additional components that allow it to connect to the Azure Data Factory. This workspace was created for us as part of the work to integrate with the Data Core, allowing it to push data into the workspace directly.

Customised workspace templates can be built, should we need them, for other functionality too.

To create a workspace, go to the SDE home page, select **Workspaces** from the menu on the left, and click **Create new**. The options are identical for the workspaces described so far, as shown below.

<img width="511" alt="1001 workspace options" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/2ebdb323-8450-4f8a-8105-84fb2d298c11">

Fill in the name and description. The **Shared Storage Quota** is optional, but storage is cheap, and having shared storage will make multi-user projects much easier to manage, so it's a good idea to add 100 - 500 GB storage, or more, depending on the project nature. _Not_ having shared storage means that the only way to persist data from a VM is to export it via the airlock, which can be a lot of overhead, whereas using shared storage means researchers can create & destroy VMs at will, without losing their data.

Leave the **App Service Plan SKU**, **Address space size**, and **Workspace Authentication Type** options at their defaults, as well as the checkboxes below them. We haven't yet experimented with all these options to understand their significance.

Then click **Submit**, and sit back while the workspace is created. This can take several minutes, or longer, if the TRE is busy elsewhere.

### Installing Guacamole

### Enabling the airlock mechanism
Once a workspace exists, it needs to be coupled to the Airlock Review workspace so it can use it to import or export data. This can't be done at the time you create the workspace, because it needs information that doesn't exist at that point, namely, the ID of the Apache Guacamole service running in the workspace.

To enable the airlock, then, go into your workspace, and on the **Overview** tab, click **Update**, on the top-left of the page. The **Update** button allows you to change some of the parameters of your workspace on the fly, and the one you want is to check the **Configure Review VMs**, which then opens a new submenu for you to fill in.