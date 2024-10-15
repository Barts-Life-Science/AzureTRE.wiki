WEAKNESS: The penetration testing reveals that the default configuration of the SDE App Service for the Air Lock Notifier is weak, particularly that it permits interactions over unencrypted HTTP protocol.
Findings: This is the default configuration of the SDE Airlock Notifier. It by default disabled the HTTPS only flag by setting its value to “off”.

![image](https://github.com/user-attachments/assets/e49f223b-775d-49d1-9a16-f3d55c3da55f)

Solution:
The solution to fix this is to manually set this flag to “on”. 
STEPS.
1.	Login to the Organization’s Azure Tenancy “BH-LS-PMP TRE” using the Azure Portal.
2.	Within Azure Portal, Search for “Logic apps” And click on it.

![image](https://github.com/user-attachments/assets/b18bd454-7b9f-4a43-922d-4fea0df8de23)

3.	On the Logic apps page, click on the “airlock-notifier-app-sdebeta” logic app.

![image](https://github.com/user-attachments/assets/45d00117-94ca-42dc-ab1d-43f75fb2fbde)

4.	On the “airlock-notifier-app-sdebeta” logic app page, click on “configuration” which is under “settings”. Select the “on” option and click on the “save” button.

![image](https://github.com/user-attachments/assets/a840d8ab-cb8e-4ada-9ec4-3bf26a44ea06)
