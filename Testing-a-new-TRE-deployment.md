# Testing a new SDE deployment

There are several things to test with a new SDE, and they have to happen in the right order. A minimal plan looks something like this:
* Deploy the SDE
  * Deploy all workspace and service templates
  * Ensure the firewall is deployed (normally as part of the basic deployment)
  * Deploy a shared certificate service for Nexus
  * Deploy the Nexus shared service

* Deploy a Base workspace
  * Deploy Guacamole
    * Deploy Linux and Windows VMs
    * Test connectivity and basic functionality

* Deploy an Airlock workspace
  * Deploy the Airlock Notifier shared service
  * Configure the Airlock Notifier - probably by hand (no, we don't have documentation for that yet)
    * Test the airlock from your workspace

* Deploy the ADF shared service
* Deploy an ADF workspace
  * Test the ADF workspace... somehow...

* Test deploying the remaining shared services, at least some of them:
  * Admin VM
  * Gitea

* Test the remaining Workspace services, at least the most important ones:
  * Gitea
  * AzureML
  * MySQL
  * MLflow
  * AzureSQL (currently seems to be broken)
  * Azure Databricks

Make sure to clean up afterwards, testing deletion is as important as testing creation.

If there are any errors during deployment, check the [upstream repository issues](https://github.com/microsoft/AzureTRE/issues), see if it's already known.