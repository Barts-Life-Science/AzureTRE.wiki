Exercise Upgrade plan for the TRE codebase.
This task is to simulate an update rolling scenario of moving from one product version to another. The idea is to have a consistent well architected deployment strategies across agreeable deployment environments.

This task is continuum and as such this documentation is subject to review and not final. 
Having a progressive rollout of updates in mind from development to Production, without destroying the anything in the production. 
below are the areas of the system that have been tested for deployment purpose.
1.	Deployment of our alpha version.
2.	Deployment several shared services: Firewall, Nexus Certificate, Nexus, Airlock Notifier. 
3.	Deployment of a Base workspace.
4.	Deployment of Guacamole, and a Linux VM and Windows VM.
5.	Create an airlock request, submit it, but did not approve it.
After all the above were deployed, updates to the beta version, from tag v2.0.0-beta were done and then deployed while preserving the configuration of the existing deployment.
After the updates were made, the below verifications were done to confirm that the deployment did not break any infrastructure that is already provisioned in the system and that all data in the system were not lost.
1. Verified that every service can be disabled and re-enabled.
2. Verified that the old Linux and Windows VMs can be deleted.
3. Verified that new Linux and Windows VMs can be created.
4. Verified that a new workspace can be created.
5. Verified that Guacamole can be created in that workspace.
6. Verified that all the workspaces and services can be deleted.

Considerations for deploying new updates.
1. The configuration parameters for the major deployment environments must be kept safe in a read only environment.
2. Automate the process using CI/CD approach leveraging on GitHub Action
3. Have deployment slots. DEV (for development works), UAT (for testing new releases), Prod(MVP/production environment).
4. Back Up plan.
5. Roll back plans.
6. We need to develop a strategy to put the system in disabled mode during roll out window only for major updates to reduce the risk of users’ operations impacting the deployment and vice versa.

To achieve the above, we need 
1. at least 3 different SDE environments (DEV, UAT and PROD).
2. configure the Github Action to point to different deployment slots.
3. Develop deployment script.
4. Configure the deployment automation. We have a few options here depending on the changes made: 
      A. Automate the process to deploy the system from end to end. This will go through the process of the doit-all.sh and the only-the-good-bit.sh 
      solutions. 
      B. Automate the process to be flexible for users to dictate the deployment bit. A good example of where we will need this is the update of changes 
      made to the guacamole templates.

