AUTO SHUTDOWN IDLE VMs

Purpose: The purpose of this solution is to preserve compute resource and reduce costing in situations where users leave their VM(s) running for more than 1 hour without use and the machine is in idle state of CPU usage of <5

SCOPE: This scope of this solution is targeted at that SDE BETA level. This means that it is only the Machines that are idle (running for >=1h) and within the SDE Beta environment that will be deallocated.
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
1.	Azure Policy on the subscription: Azure Policy name Auto-vm-shutdown was set up on the precision medicine tenancy’s subscription. This helps to listen to the creation of VMs in the subscription and sends available data to a log analytics workspace. The reason the policy is setup at the subscription level is because when a new VM is created within SDE, it is created inside the SDE workspace resource group. So, if the policy is setup at the resource group level, only the VMs within that resource group will be captured. This is not what we want, instead we want all the VMs created within the SDE Beta environment to be captured.
![image](https://github.com/user-attachments/assets/5a3ffbae-f09e-4264-bcba-55a859301ae2)
2.	Log Analytics Workspace: A log analytics workspace named [Monitor-New-VM](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Monitor-New-VM) was created, and this is where the azure policy above sends all collected data to for further querying.
 

3.	Alert: Within the [Monitor-New-VM](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Monitor-New-VM)  Log analytics workspace, An alert named Monitor-New-VM was created. The purpose of this is that when data becomes available in the Log Analytics workspace, it calls an action group.
 
4.	ActionGroup: Within the [Monitor-New-VM](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/Monitor-New-VM)  Log analytics workspace, An action Group named [vm-auto-shutdown-Ag](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true) was created. The purpose of this is to call the Azure runbook which is one of the Azure’s automation solutions for running custom solution scripts.
 

5.	Azure RunBook: An Azure Runbook named XXXX was created with the organization automation account named [bh-automation-acc](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.Automation/automationAccounts/bh-automation-acc). The purpose of this is to host the solution that upon triggered, maps the newly created VM to the Data collection rule.
 

 

Successful run of the solution looks like this:
 

6.	Data collection Rule: A data collection rule named [Vm-Auto-Shutdown-Coll-Rule-BETA](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/asset/Microsoft_Azure_Monitoring/DataCollectionRules/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/mgmt-sde-beta/providers/Microsoft.Insights/dataCollectionRules/Vm-Auto-Shutdown-Coll-Rule-BETA) was created. The purpose of this is to aggregate VMs and collect their metric data and then send it to a log analytics workspace. 

The workflow of mapping every newly created VM in the SDE environment to the data collection rule (DCR).
 

 

Azure Policy  Log Analytics Workspace  Alert  Action Group  Azure RunBook  Data collection Rule

The shutting down of all Idle Machine(s)
	Configurations
1.	Log analytics workspace: A log analytics workspace named [sde-beta-vm-auto-shutdown](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/sde-beta-vm-auto-shutdown) was created. This is where the Data collection rule named [Vm-Auto-Shutdown-Coll-Rule-BETA](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/asset/Microsoft_Azure_Monitoring/DataCollectionRules/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/mgmt-sde-beta/providers/Microsoft.Insights/dataCollectionRules/Vm-Auto-Shutdown-Coll-Rule-BETA) above sends aggregated metrics data to for querying.
 
2.	Alert: Within the [sde-beta-vm-auto-shutdown](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.OperationalInsights/workspaces/sde-beta-vm-auto-shutdown) Log analytics workspace, an alert named Shutdown-idle-VMs was created. This queries the Log Analytics workspace in search for an Idle Machine. Upon the detection of any, it calls the action group.

 

3.ActionGroup: An action Group named [shutdown-idle-vms](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true) was created. The purpose of this is to call the Azure runbook which runs the solution to shut down the Idle machine.
 

4.Azure RunBook: An Azure Runbook named XXXX was created with the organization automation account named [bh-automation-acc](https://portal.azure.com/?feature.tokencaching=true&feature.internalgraphapiversion=true#@BHPrecisionMedicine.onmicrosoft.com/resource/subscriptions/87ad76be-f07f-4c25-b344-9a37c52d9c66/resourceGroups/rg-sdebeta/providers/Microsoft.Automation/automationAccounts/bh-automation-acc).  The purpose of this is to host the solution that upon triggered by the action group, shuts down the Idle machine.































































