AUTO SHUTDOWN IDLE VMs

Purpose: The purpose of this solution is to preserve compute resource and reduce costing in situations where users leave their VM(s) running for more than 1 hour without use and the machine is in idle state of CPU usage of <5 by shutting down the idle machine. Importantly, it disables the connect button on SDE as the machine goes to deallocated state after shutting down.

SCOPE: The scope of this solution is targeted at that SDE BETA level. This means that it is only the Machines that are idle (running for >=1h and has cpu usage of <5 ) and within the SDE Beta environment that will be deallocated.
Configuration
1.	Set up a data collection rule: This helps to specify the type of data needed and specify the data processing and collection point.
2.	Log Analytics workspaces: This helps to house data for querying, alerting and actioning.
3.	Alerts: This helps to periodically query the system in search for Idle machine and upon the detection of any, it notifies an action group.
4.	Action Group: This helps to call the solution that runs the job
5.	RunBook: This is the automation solution that hosts the solution that runs the job.
6.	Azure Policy: This helps to detect the creation a new machine across the organization tenancy.
7.	Data collection Rule: The purpose of this is to aggregate VMs and collect their metrics data and then send it to a log analytics workspace for further processing. 

SETUP:
The setup of this solution is partitioned into two.
1.	The mapping of every newly created VM in the SDE environment to the data collection rule (DCR). 
2.	The shutting down of all Idle Machine(s)
SETUP Explanation:
The mapping of every newly created VM in the SDE environment to the data collection rule (DCR). 
Configuration
1.	Azure Policy on the subscription: Azure Policy named Auto-vm-shutdown was set up on the precision medicine subscription. This helps to listen to the creation of VMs in the subscription and sends available data to a log analytics workspace. The reason the policy is setup at the subscription level is because when a new VM is created within SDE, it is created inside its own unique SDE workspace resource group. So, if the policy is setup at the resource group level, only the VMs within that resource group will be captured. This is not what we want, instead we want all the VMs created within the SDE Beta environment to be captured.

![image](https://github.com/user-attachments/assets/fb0fd862-b0f5-4914-9155-081b1e7c099d)

2.Log Analytics Workspace: A log analytics workspace named [Monitor-New-VM](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Monitor-New-VM) was created, and this is where the azure policy above sends all collected data for further querying.

![image](https://github.com/user-attachments/assets/9e72306b-4030-4831-89c0-60ceda4f52e5)

3.Alert: Within the [Monitor-New-VM](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Monitor-New-VM)  Log analytics workspace, An alert named Monitor-New-VM was created. The purpose of this is to call an action group when data becomes available in the Log Analytics workspace.

![image](https://github.com/user-attachments/assets/969173e9-2ce4-469c-b318-811a25dcaebe)

4.ActionGroup: Within the [Monitor-New-VM](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Monitor-New-VM)  Log analytics workspace, An action Group named [vm-auto-shutdown-Ag](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true) was created. The purpose of this is to call the Azure runbook which hosts the custom solution.

![image](https://github.com/user-attachments/assets/9dbca0f5-a877-4668-9f0b-e144f92c6489)

5.Azure RunBook: An Azure Runbook named Monitor-New-Vm was created with the organization automation account named [bh-automation-acc](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.Automation/automationAccounts/bh-automation-acc). The purpose of this is to host the solution that upon triggered, maps the newly created VM to the Data collection rule.

![image](https://github.com/user-attachments/assets/bc124e05-aeaf-43a3-b320-b12cc566d473)

![image](https://github.com/user-attachments/assets/8b8fb19f-0ca8-4500-831f-7d6413b0fa9d)

![image](https://github.com/user-attachments/assets/2cbacd44-22ec-4f32-b5ec-4224e7617540)

6. Data collection Rule: A data collection rule named [Vm-Auto-Shutdown-Coll-Rule-BETA](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/asset/Microsoft_Azure_Monitoring/DataCollectionRules/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/mgmt-sde-beta/providers/Microsoft.Insights/dataCollectionRules/Vm-Auto-Shutdown-Coll-Rule-BETA) was created. The purpose of this is to aggregate VMs and collect their metric data and then send it to a log analytics workspace.


![image](https://github.com/user-attachments/assets/11ebf5c1-a80c-4a1b-84c7-619cdd0fa903)

![image](https://github.com/user-attachments/assets/781dd3af-7d7b-4226-b59d-bfa66d06d398)

The workflow of mapping every newly created VM in the SDE environment to the data collection rule (DCR).
Azure Policy  Log Analytics Workspace  Alert  Action Group  Azure RunBook  Data collection Rule

The shutting down of all Idle Machine(s)

Configurations

1.Log analytics workspace: A log analytics workspace named [sde-beta-vm-auto-shutdown](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/sde-beta-vm-auto-shutdown) was created. This is where the Data collection rule named [Vm-Auto-Shutdown-Coll-Rule-BETA](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/asset/Microsoft_Azure_Monitoring/DataCollectionRules/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/mgmt-sde-beta/providers/Microsoft.Insights/dataCollectionRules/Vm-Auto-Shutdown-Coll-Rule-BETA) above sends aggregated metrics data to for querying.

![image](https://github.com/user-attachments/assets/1306b8ca-46c3-409f-8bc5-6568a88cd502)

2.Alert: Within the [sde-beta-vm-auto-shutdown](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/sde-beta-vm-auto-shutdown) Log analytics workspace, an alert named Shutdown-idle-VMs was created. This queries the Log Analytics workspace in search for an Idle Machine. Upon the detection of any, it calls the action group.

![image](https://github.com/user-attachments/assets/d97da3bb-ded3-432e-9997-1f22cf349308)

3.ActionGroup: An action Group named [shutdown-idle-vms](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true) was created. The purpose of this is to call the Azure runbook which runs the solution to shut down the Idle machine.

![image](https://github.com/user-attachments/assets/94c7c263-f262-4130-a682-bc29056fc895)

4.Azure RunBook: An Azure Runbook named vm-auto-shutdown was created with the organization automation account named [bh-automation-acc](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.Automation/automationAccounts/bh-automation-acc).  The purpose of this is to host the solution that upon triggered by the action group, shuts down the Idle machine.

![image](https://github.com/user-attachments/assets/8ba2257d-a939-44ed-9c85-a85cbcd483a1)

![image](https://github.com/user-attachments/assets/7bfbac21-000a-4507-9358-196f525f6f6e)
