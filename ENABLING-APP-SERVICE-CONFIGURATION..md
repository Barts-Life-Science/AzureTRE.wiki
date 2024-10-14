ENABLING APP SERVICE CONFIGURATION.
WEAKNESS: The penetration testing reveals that the default configuration of the SDE App Service for the Air Lock Notifier is weak, particularly that it permits interactions over unencrypted HTTP protocol.
Findings: This is the default configuration of the SDE Airlock Notifier. It by default disabled the HTTPS only flag by setting its value to “off”.

![image](https://github.com/user-attachments/assets/79f9432c-74b6-43f1-8c76-e7dca770056b)

Solution:
The solution to fix this is to manually set this flag to “on”. 
STEPS.
1.	Login to the Organization’s Azure Tenancy “BH-LS-PMP TRE” using the Azure Portal.
2.	Within Azure Portal, Search for “Logic apps” And click on it.

![image](https://github.com/user-attachments/assets/c2140be0-7243-4149-bee6-7b775f7e9adf)

3.	On the Logic apps page, click on the “airlock-notifier-app-sdebeta” logic app.

![image](https://github.com/user-attachments/assets/037ab860-d4c9-42da-904e-08befcaf6d0d)

4.	On the “airlock-notifier-app-sdebeta” logic app page, click on “configuration” which is under “settings”. Select the “on” option and click on the “save” button.

![image](https://github.com/user-attachments/assets/5a18d24e-5604-4c30-bec1-5d766dde7236)
