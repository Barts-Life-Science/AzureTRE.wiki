SECTION1: This section shows how to access the cost management data in the database.

SECTION2: This section shows how to access the solution deployment in the azure automation account. (Scroll down to this section if this is what wish to know).

Login to PMP subscription on Azure.

On the Azure home page search for SQL DATABASE in the top middle search bar and click on SQL DATABASES under services section.

![image](https://github.com/user-attachments/assets/f98f3882-d9cc-4629-9a93-c7d7a2aaf373)

You should see the below page.

![image](https://github.com/user-attachments/assets/0a64e4f2-4baf-46ac-9c69-1de56af29b58)

Click on the sde_costmanagement_prod_db (sde-costmanagement-prod-db-server/sde_costmanagement_prod_db) 
You should see the below page

![image](https://github.com/user-attachments/assets/66aaf398-3331-48d4-85e3-482f7e1a598d)

Click on the QUERY EDITOR (PREVIEW) and then click on continue as “you”.

![image](https://github.com/user-attachments/assets/b80494b6-fc83-4709-9305-2b77f2922d06)

You should see the screen below.

![image](https://github.com/user-attachments/assets/bce49b8c-dccb-47d3-88a8-1430370b3167)

If you are unable to access the database, due to role/permission issue, follow this steps to grant the required permission.
You will need to grant the Storage blob data Owner role role on the subscription rather than the db itself.
 
on the overview page of the PMP subscription, click on the Access control (IAM)  and grant the Storage blob data Owner role

Go back to the database and click on the Query editor (preview) and login as *you*

Dropdown on the table and you should see the tables in the database. you can query the tables to see the data.

![image](https://github.com/user-attachments/assets/930403b3-ce32-4da0-84a7-c47b1369b778)
**___________________________________________________________________________________________________________________________**

SECTION2


On the Azure home page Search for Automation account  in the top middle search bar and click on SQL DATABASES under services section.

![image](https://github.com/user-attachments/assets/62e33b32-863a-4848-a2a4-6d7a71f82455)

You should see the below image.

![image](https://github.com/user-attachments/assets/6ba7291d-bdc7-466b-8f58-1729ea66bb95)

1. Click on the **bh-automation-acc**
2. Drop down **Process automation**
3. Click on **Runbooks**
3. Click on **cost-management-prod**

You should see the below image

![image](https://github.com/user-attachments/assets/855b5db6-a071-4b8b-89a7-5d7743f7c97b)


1. Click on **Overview**

2. Click on **view** to see the deployment in read only mode

**NOTE: To Modify the code, click on edit**

![image](https://github.com/user-attachments/assets/ebdf4476-5766-452c-82e5-e0037326429a)

![image](https://github.com/user-attachments/assets/f00033e5-ed5c-4a3a-8cd0-235ce560c591)

