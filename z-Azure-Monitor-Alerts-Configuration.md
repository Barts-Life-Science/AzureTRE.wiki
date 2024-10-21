This documentation explains the configuration of our Azure Monitor Alerts which it aims to create a high visibility for business-critical operations in Azure.

As identified by the penetration report, below are important alerts that have been created.
• Create Policy Assignment activity log alert exist 
• Create or update Network Security Group activity log alert exist 
• Delete Network Security Group activity log alert exist
• Create or update Network Security Group Rule activity log alert exist 
• Delete Network Security Group Rule activity log alert exist 
• Create or update Security Solution activity log alert exist 
• Delete Security Solution activity log alert exist 
• Create our update or delete SQL Server Firewall Rule activity log alert exist

Implementation:
To set up these Alerts, we need 3 different things.
A.	Resource Group.
B.	Action Group.
C.	Alerts.
Resource Group: This is the Organization layer that contains both the Action Group and the Alerts.
Action Group: This is the feature that defines what happens when the alerts conditions are met. It is primarily called by the alerts to execute an action. In this case, the action is to send emails to the specified contacts.
Alerts: This is what monitors the organization’s Azure Tenancy and listens to changes based on the policy set. Whenever there is any change that matches the condition specified when setting the alert up, an Action group is called.



IMPLEMENTATION.
RESOURCE GROUP CREATION:
Create a resource group named Alert-and-Monitoring.
1.	Login to the Organization’s Azure Tenancy “BH-LS-PMP TRE” using the Azure Portal.
2.	Within Azure Portal, Search for “Resource Group” And click on it.

![image](https://github.com/user-attachments/assets/04c18b7e-ce4f-4877-96b3-f238597b76ed)

3.	On the “Resource Group” page, click on the “Create” button to create a new resource group.
![image](https://github.com/user-attachments/assets/aaa9ea1f-13df-4b39-8e90-f65e2393673c)

4.	Ensure you are using the “BH-LS-PMP TRE” subscription, Provide the Name of the resource group. In this case, it is Alert-and-Monitoring” and then set the Region to (Europe) UK South. And then click on “Review and Create”.

![image](https://github.com/user-attachments/assets/e63c567a-a62e-4ba1-8077-8e0c69c971b8)

![image](https://github.com/user-attachments/assets/db092b1c-e1b6-44bb-b042-943b21d20915)

Action Group Creation
	Create an action group named Alerts and Monitoring Notification AG.
1.	Login to the Organization’s Azure Tenancy “BH-LS-PMP TRE” using the Azure Portal.
2.	Within Azure Portal, Search for “Monitor” And click on it.

![image](https://github.com/user-attachments/assets/c3bdd581-1e09-42a1-a710-a1b3e4a05423)

3.	On the left pane of the “Monitor”, click on “Alerts”.

![image](https://github.com/user-attachments/assets/cf24a9cb-c423-46d9-a717-49c927fe2698)

4.	Click on “Action groups” to see the list of Action groups.

![image](https://github.com/user-attachments/assets/a58f41b1-ea4a-47fc-9d76-021a53317c46)

5.	On the “Action group” page, click on the “Create” button to create an action group.

![image](https://github.com/user-attachments/assets/fc17cfb1-4a81-461d-95e6-5b12af53a8ee)

6.	On the “Create” page, select the “BH-LS-PMP TRE” subscription in the Subscription field. Drop down on the Resource group field and select the resource group created above. (Alerts-and-Monitoring”. In the “Action group name” field, provide the name of the Action Group. “Alerts and Monitoring Notification AG”. In the “Display name”, populate the field with a descriptive name. Here, I have used “Notofica-AG”. After that, click on the “Review + Create button”.

![image](https://github.com/user-attachments/assets/be5310d6-c93c-466d-b5fe-982726d351f9)

7.	Click on the “Create” button.

![image](https://github.com/user-attachments/assets/544f2141-0e9c-4e3d-9949-6eaaa930f8f3)

![image](https://github.com/user-attachments/assets/00ffdc86-c412-46c6-90a0-dc04ccaa7874)

ALERTS CREATION:
1.	Login to the Organization’s Azure Tenancy “BH-LS-PMP TRE” using the Azure Portal.
2.	Within Azure Portal, Search for “Monitor” And click on it.

![image](https://github.com/user-attachments/assets/55b579e7-cb04-46e6-8b03-9162b13bbdcf)

3.	On the left pane of the “Monitor”, click on “Alerts”.

![image](https://github.com/user-attachments/assets/ec4fd69c-297e-459f-9d95-701029ba5db8)

4.	Click on the “Alert rules” button to see the list of Alert rules.

![image](https://github.com/user-attachments/assets/89687cb1-87c8-4227-9a7c-cfc7b7f5cec9)

5.	Click on the “Create” button to create a new Alert rule. 

![image](https://github.com/user-attachments/assets/6e181642-51e7-4784-9b2a-4d77f4dcfb32)

6.	Click on the “select scope” button and select BH-LS-PMP TRE” subscription and then click on the “Apply” button” and then click on the “condition” button.
![image](https://github.com/user-attachments/assets/28c9dca8-663e-4e8e-aa1e-aa9d414eefa3)

7.	On the “condition” page, click on “see all signals” and search for the alert you would like to create (one of the above). In this example, I am creating an alert for “create or Update Account”. This means that whenever there is a creation of new account, the alert gets triggered and sends email to the emails specified in the Action group created above. After that, click the “Apply” button and then click on “Action”.

![image](https://github.com/user-attachments/assets/92de2736-ea23-499e-82d6-18424f5546af)

8.	On the “Action” page, click on the “use action groups” then click on the “select action groups”. Make sure you are on the “BH-LS-PMP TRE” subscription and then check the Action group created Above. “Alerts and Monitoring Notification AG” and then click on the “select” button. After that, click on the Details button.

![image](https://github.com/user-attachments/assets/a79b1362-e667-4d53-a957-0411f8844b13)

9.	On the “Details” page, drop down on the “resource group” field and select the resource group created above. (Alerts-and-Monitoring). Then, give the Alert Rule a name. (Account creation-operation Alert). Then click on the “Review + Create” button.

![image](https://github.com/user-attachments/assets/250cd95d-56c0-43bb-86e2-3ef37989372e)

10.	Click on the “Create” button to create the Alert.

![image](https://github.com/user-attachments/assets/b888ff89-b843-4c41-ad20-933778334ef1)

![image](https://github.com/user-attachments/assets/f005ecc7-2669-44b4-a358-17accb635cec)


