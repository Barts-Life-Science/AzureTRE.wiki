# Using your workspace

You access your workspace [via the web](https://sde002.uksouth.cloudapp.azure.com/), once you've been assigned an appropriate role. A workspace consists of several **workspace services**, plus also access to **shared services**, which are shared by all the workspaces in the SDE. The **Workspace Administrator** can manage resources in their own workspaces, but cannot manipulate the shared services. A **Workspace researcher** can use resources, but not create/manipulate them (TBC).

## Getting access to the SDE

As of July 2024, the alpha release of the SDE is only open to specific users, contact us if you think you should be among them. If you have been given access to it, you can log in at https://sde002.uksouth.cloudapp.azure.com/, usually using your usual Barts Health credentials, or we may provide direct logins in special cases.

## Resource hierarchy: SDE, Workspace, User
Within the SDE, resources are grouped into Projects, which then have project-level resources. These project-level resources may also have user-level resources. Projects are hosted in a **workspace**, so both terms refer to the same thing as far as the SDE is concerned.

Some examples of workspace services:
* **Gitea** is a git repository management system. This should be installed once in each workspace to allow you to use git to share and manage your code.
* **Apache Guacamole** is a virtual desktop management system. This allows you to create virtual machines (Linux or Windows), and then get a virtual desktop to access them. Guacamole itself is a project-level resource, so you only need one per workspace, but the VMs created in it are specific to the user, so they are a user-level resource, not shared among multiple users.
* **MySQL** is a standard SQL database service, which, again, probably only needs one deployment per workspace. Each MySQL service can hold multiple databases, each with their own permissions.
* **Azure Databricks** and **MLflow** are available for machine-learning projects.

There are other services available, and new services can be created by building templates for them. If you have a need for a service that's not currently represented, [contact us](mailto:bartshealth.researchdatasupport@nhs.net).

## Accessing a workspace
When you log into the SDE, your initial view will look something like this. There will be a separate workspace for each project you have access to, in this example, there's only one project.
<img width="1364" alt="An empty workspace" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/e63fccfa-c5df-494c-b521-0ac7e74dd98b">
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

Click on the workspace to get the **Workspace Overview** page. There are other tabs there you can explore, to get more information about your workspace.
<img width="1359" alt="01 workspace overview" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/cb37e2e3-530b-4364-b982-0e0a891150c1">

The workspace currently has no services in it. Using the **Create new** button on the right will bring up a menu of resources which you can choose from, then you fill in the form with a few parameters, and submit the form. Your workspace resources will then appear here, as you can see in the next screenshot. Here, we see a **Gitea** service, which is still deploying, and a **Guacamole** service, which is ready for use.
<img width="1348" alt="03 workspace with services" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/ec7399a8-03da-4e57-ba18-9d3f3eb51e34">





## Importing data to the TRE

## Exporting data from the TRE

## More details about workspaces

## Considerations for workspace managers
Cost efficiency

<img width="1358" alt="04 Virtual Desktop service" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/79f4cbc0-8b56-41a8-88c3-0d72db3298fa">

<img width="1351" alt="05 Choose a VM type" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/0fa82277-bf0f-41ea-90f5-be7c73bc911b">

<img width="648" alt="06 Fill in the parameters" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/4e91ad5f-b913-4c0e-b8b7-91d36732f29d">

<img width="1264" alt="07 VM is being created" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/3144bc17-4685-457b-a8c2-15e2b857a773">

<img width="1348" alt="08 Follow VM creation process" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/e683a916-2199-4e47-9f3f-f958afdc17ba">

<img width="1352" alt="09 VM is there" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/a7879575-e084-4713-a585-4b4684f25327">

<img width="740" alt="10 VM action buttons" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/31bb814e-4284-41f9-999a-be461162a807">

<img width="809" alt="11 Guacamole with booted VM" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/63f8c823-3d1b-4b52-828c-68b2ae22af02">

<img width="1357" alt="12 Linux Desktop" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/98889395-f338-44bc-bc1d-10ed44b75ca0">

<img width="917" alt="13 Linux Desktop with terminal" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/e3a8d2c1-c29f-4ce4-b60d-dfdcc0e8ffd6">

<img width="652" alt="14 VM action menu from Guacamole" src="https://github.com/Barts-Life-Science/AzureTRE/assets/153200306/f572e621-a0cd-4603-9d8e-b10b2bce8dc5">





