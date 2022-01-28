## Set Up backend system on Azure Virtual Machines

Prerequisite
* Windows Server 2019
* SQL Server 2016
* Deployment Files **Publish.zip**
* Databse Files **deafspeak.mdf** **deafspeak_log.ldf**

### Step 1: Install IIS in Windows Server 2019
[Installation Guide](https://www.youtube.com/watch?v=HdJo3OumrGo)

### Step 2: Install SQL Server 2016
[Installation Guide](https://www.youtube.com/watch?v=zk-FnngDy0k)

Note: 
* Need to select **Mixed Mode**, setup password **199610240As** and **Add current user**
<br><br>
![Mixed Mode](https://user-images.githubusercontent.com/62185825/104738353-619c5d80-5780-11eb-9bef-3b08a355109d.png)

### Step 3: Import Database
Attch the database files **deafspeak.mdf** **deafspeak_log.ldf** <br>
[Database Attachment Guide](https://www.youtube.com/watch?v=zUdNyw4r5Tc)

### Step 4: Deploy Publish Folder
Unzip **Publish.zip**
<br>
[Deployment Guide](https://www.youtube.com/watch?v=qDoeM2TI0Hk&t=223)
<br><br>
Note:
* Remove the **Default Web Site**
* The **Physical path** should be the path of the **Publish** Folder
<br><br>
![Physical path](https://user-images.githubusercontent.com/62185825/104755291-353f0c00-5795-11eb-8a61-c907c3adbff2.png)
* For the **permission** issue, please follow the steps below [Permission Guide](https://www.softwareok.com/?seite=faq-Windows-7&faq=105): 
1. Right click **Publish** Folder
2. Select **Property**
3. Click **Edit**
4. Click **Add**
5. Enter **Everyone**
6. Tick **Full Control**
7. Click **Apply**

### Step 5: Test the system
Try the link http://localhost

### Step 6: Set up the Azure Virtual Machines so that the IP address is public to everyone

## Build and Install APP
* deafspeak.apk
* 3dmouth.apk
* jumpforfun.apk

### Build and Install the APP on the Android device, make sure all the permissions are allowed

## Usage of APP

[Usage Guide](https://1drv.ms/v/s!AsRFK-pQ6j7RiApSCLGnxl5P6JF4?e=S2veuO)

Launch the deafspeak.apk APP, login the APP with the username and password below

| User |
| ---- |
| Username: A1234567B |
| Password: 123456 |

## Cube-Hub

### Cube-Hub requires hardware, so it is hard to setup here. If you are interested in it, you can contact us at anytime.
