The Enablement of Windows SMB Signalling
This setting is a way of controlling how secure file sharing is on a Windows computer, especially for files that are shared over a network using a system called SMB (Server Message Block). SMB is what allows computers on a network to share files, folders, and printers with each other.
Our Scenario:
We infiltrate and exfiltrate data through the airlock mechanism and share data between computer within a project using the shared storage, leveraging on Microsoft architectures and security. We do not have any immediate need to share files over the network using the SMB. Even though our file sharing mechanisms are limited and restrictive, it is imperative to adhere to the recommendation of penetration report by Quorum Cyber.
•	Where It’s Located: This setting is in the computer’s registry, which is like a big database where Windows keeps a lot of important settings. It’s a bit like a control panel for how Windows operates.
•	What It Does: The setting RequireSecuritySignature determines if extra security is required when someone tries to access shared files on the SDE computer over the network.
•	The Value: Right now, the setting is set to 0, which means no extra security is required. This is not what we want. We want every security we can get within our SDE environment.
Enabling the windows SMB Signalling:
Press Win + R to open the Run dialog box. In the box, type “regedit” and press the enter button.

![image](https://github.com/user-attachments/assets/98a5be9b-d357-4d3e-969d-51abd51c8aec)

This will open the registry editor. 

![image](https://github.com/user-attachments/assets/cd98dd4d-deb5-4236-8062-73a9e7605944)

In the registry editor, navigate to the following path.
HKEY_LOCAL_MACHINE --> System --> CurrentControlSet --> Services --> LanManServer --> Parameters
In the Parameters folder, look for the “RequireSecuritySignature” and double click it.

![image](https://github.com/user-attachments/assets/e16d3876-fe92-4a9b-9140-4243fadcc375)

Change the value in the “value data” field from 0 to 1.

![image](https://github.com/user-attachments/assets/d6012125-179d-4ea1-a01e-9fdd2c66a7d7)

Click ok, close the registry editor, and restart the computer.

Programmatically Enabling the windows SMB Signalling in our custom images.
In the process of building the custom image, set the SMB enabling value to 1 using the below code.
reg add "HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\LanManServer\Parameters" /v RequireSecuritySignature /t REG_DWORD /d 1 /f 

After programmatically running the above code, go back to the HKEY_LOCAL_MACHINE --> System --> CurrentControlSet --> Services --> LanManServer --> Parameters
In the Parameters folder, you will notice that the “RequireSecuritySignature” has changed to "enablesecuritysignature". Double click it and the value should be 0.

![image](https://github.com/user-attachments/assets/06ded08f-34eb-4914-9190-c74874cf33b8)
