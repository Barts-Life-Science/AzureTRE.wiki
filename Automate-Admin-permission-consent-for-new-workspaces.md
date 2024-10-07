**GRANT ADMIN PERMISSION:**
Purpose: The purpose of this is to automate the admin permission consent that pops up when a new project is created within the SDE environment. 
![image](https://github.com/user-attachments/assets/40a323ac-a708-4488-8039-4d61143e77e8)

SCOPE: The scope of this solution is targeted at that SDE BETA level. This means that it is only the project that is created within the SDE Beta environment that will be automated for admin grant permission.

**What is addressed?**
When a new workspace/Project is created within the SDE environment, a few resources are deployed within the organization’s Azure cloud. One of which is an enterprise application which serves as the gateway API to accessing the project. As the workspace/Project is created in the SDE environment, the SDE environment requires it has the necessary permissions and as a result pops up an admin permission grant window. We do not want to see this window and thus the need to programmatically automate the admin consent.

**Solution:** The solution that resolves the pop up is programmatically granting the Enterprise App of the newly created project access to the enterprise Application of the SDE environment.
**Configuration**
1.	Log Analytics workspace: This helps to house data for querying, alerting and actioning.
2.	Diagnostics Settings: This listens to the creation of a new enterprise APP and sends the data from the Microsoft Entra ID to the Log analytics 
        workspace.
3.	Alerts: This helps to periodically query the Log analytics workspace in search for newly created enterprise Application and upon the detection of 
        any, it notifies an action group.
4.	Action Group: This helps to call the solution that runs the job.
5.	RunBook: This is the automation solution that hosts the solution that runs the job.
**SETUP:**
1.	Log analytics workspace: A log analytics workspace [Grant-adm-perm-wrk-spce](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Grant-adm-perm-wrk-spce) was created. This is where the diagnostics settings named Grant Admin Permission Log Analytics sends aggregated data to for querying.

![image](https://github.com/user-attachments/assets/b2d47309-0a35-46df-9a33-30c2ce214064)

2.	Diagnostics Settings: A new diagnostics settings named Grant Admin Permission Log Analytics was setup on the Microsoft Entra Id to aggregate audit Logs data and send it to the [Grant-adm-perm-wrk-spce](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Grant-adm-perm-wrk-spce) Log analytics workspace.

![image](https://github.com/user-attachments/assets/25ebb306-a715-4a8d-9392-a247f4825585)

3.	Alert: Within the [Grant-adm-perm-wrk-spce](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Grant-adm-perm-wrk-spce) Log analytics workspace, an alert named Grant Admin Permission Beta  was created. This queries the Log Analytics workspace in search for a newly created Enterprise App. Upon the detection of any, it calls the action group.

![image](https://github.com/user-attachments/assets/7445f87f-2017-47f2-8411-695b9de71cfe)

4.	ActionGroup: Within the [Grant-adm-perm-wrk-spce](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Grant-adm-perm-wrk-spce) Log analytics workspace an action Group named [Grant-admn-perm-auto-Beta](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true) was created. The purpose of this is to call the Azure runbook which runs the solution to grant the Admin permission.

![image](https://github.com/user-attachments/assets/ed98c090-3032-4a95-b2e0-75a523ed43f8)

5.	Azure RunBook: An Azure Runbook named Grant-admn-perm-automation was created within the organization’s automation account named [bh-automation-acc](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.Automation/automationAccounts/bh-automation-acc).  The purpose of this is to host the solution that upon triggered by the action group, grants the Admin permission consent.

![image](https://github.com/user-attachments/assets/6d7cbffb-ec90-451b-a2e8-90f659b40eb5)
![image](https://github.com/user-attachments/assets/39297961-8635-4e8f-944e-fbd97396e022)
Output when the admin permission is successfully granted
![image](https://github.com/user-attachments/assets/b25f357e-723b-4be4-bbed-526bca7cf1e6)
