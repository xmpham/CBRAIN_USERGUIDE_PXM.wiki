## 1. Create YOUR project 

* Select Create Project

<kbd>![image](https://user-images.githubusercontent.com/115739667/234963069-b12b289b-43aa-4f52-8bb6-71a9d6096e5a.png)</kbd> 

A new window will pop up, allowing you to enter the name and description of your project 

<kbd>![image](https://user-images.githubusercontent.com/115739667/234963333-6819c164-09f2-4779-bf6f-bb2fd1ae4d16.png)</kbd>

* Click Create
* CBRAIN will confirm the creation 
* The new project will be available on your Projects list view
* You can invite others to join your project by clicking on the Edit button

<kbd>![Screenshot 2023-04-27 at 2 55 13 PM](https://user-images.githubusercontent.com/115739667/234964476-74913960-171f-493e-9ae2-8fb42908e5cd.png)</kbd>

<kbd>![image](https://user-images.githubusercontent.com/115739667/234964772-e9dfd5d4-064b-42a4-bbb3-4c0e2049d338.png)</kbd>

## 2. Upload your file(s) from Compute Canada to CBRAIN 

There are four ways to [Transfer data](Upload-files) and out of CBRAIN:
* Transfer files using the Web browser
* Upload or download files using a SFTP client to a special Data Provider
* Ask the CBRAIN admins to configure one or several Data Providers directly on a user's machine or at a user's lab.
* Create your own private data provider

##### Example: Process by creating your own private data provider
To create a private data provider, please follow the steps:

1. Go to NEUROHOB ->MAIN PAGE->STORAGE

![image](https://user-images.githubusercontent.com/115739667/234659957-e1c06adf-b98e-4d27-84d9-94f1f7a372b6.png)
 
2.  Create Storage Configuration

![image](https://user-images.githubusercontent.com/115739667/234660027-fca7dadf-d9b0-405d-9588-7506822b49de.png) 

3. Configuration of your private data provider

* HOSTNAME: this is the server’s name where you are getting the file from. 
In this example, I want to move a file from Compute Canada Beluga to the private data provider hosted in CBRAIN
* USERNAME of your Compute Canada Account
* PATH: where the file is located in Beluga

![image](https://user-images.githubusercontent.com/115739667/234660210-db0bac95-86fa-4b2c-8094-082c9229b344.png)

4. SSH KEY SET UP

Before saving your configuration, you will need to configure the SSH in your host storage.
A public SSH key needs to be added to the authorized keys of the user on the host. Paste the SSH key bellow in a text file 
•	If you use the nano or pico text editor, please make sure to use the
`-w`
option to prevent the editor from splitting the line of the key. The SSH key must all be in a single long line
•	Run a command to add it to the authorized keys file on the host, as for an example the below one:
ssh-copy-id -f -i key.pub username@hostname

![image](https://user-images.githubusercontent.com/115739667/234660697-de9acbe1-d903-48e4-ba86-fc4475890fff.png)

If you prefer, you can also directly create a `.ssh` directory on your host server, add the `authorized key` file in `.ssh` and copy the SSH key in that file without using the previous command line.

![image](https://user-images.githubusercontent.com/115739667/234660916-06c5ba4c-3c7b-4570-b8cd-1dc5a39521b5.png)

Now, you can save the configuration by clicking on **SAVE CONFIGURATION**

![image](https://user-images.githubusercontent.com/115739667/234661034-d1882ecf-0371-452b-9123-6c42b0618c4d.png)

![image](https://user-images.githubusercontent.com/115739667/234661086-d9398b5b-0df2-445b-860a-bba5c34cfe49.png)
 

5. TEST CONFIGURATION & AUTO REGISTER FILES

* TEST CONFIGURATION by clicking on the button 
A message will pop up confirming the configuration is successful

![image](https://user-images.githubusercontent.com/115739667/234661194-91603ef6-d92b-46dc-9208-fccbb6801f4d.png)

* AUTO REGISTER FILES by clicking on the button will confirm you how many files have been registered

![image](https://user-images.githubusercontent.com/115739667/234661593-f75ab506-41b6-4393-babe-e991d65a5e82.png)

You can now go to your **Projects**, and you will see the new file(s) uploaded under **Files** with the private data provider name:

<kbd>![image](https://user-images.githubusercontent.com/115739667/234966098-814dc918-4772-4adc-a602-fcb58e8d5fad.png)</kbd>

## 3. Launch Cellranger count task

* Select your files and create a file list

![Screenshot 2023-04-26 at 3 55 43 PM](https://user-images.githubusercontent.com/115739667/234689229-18619543-743d-49fc-b45a-ffbc80c49317.png)

Note: In most cases, more than one file is needed to run your Cellranger project. 
However, if you only use one file, file creation will not be required. Simply select the file and launch the task as it is.

* File/ FastQL list creation

![image](https://user-images.githubusercontent.com/115739667/234689511-ba7f0a54-fa7e-4716-a045-8e02ce021f4c.png)

 * Launch 

Click on the Launch button, select the tool and **Launch cellranger count**

 ![image](https://user-images.githubusercontent.com/115739667/234662388-f97ce882-8c9d-4842-887e-ec6a9e759057.png)

* Task parameters settings

1. Choose the data provider to save your results to (for example MainStore)

![image](https://user-images.githubusercontent.com/115739667/234662517-6aa3af69-cb75-426e-89b3-60e3ac45cfb3.png)

2. Select your Project

![image](https://user-images.githubusercontent.com/115739667/234662646-ad4fba77-6432-4bec-b182-0a0b95064c4c.png)

3. Set up your Task parameters (transcription path and FASTQS data and prefix)

![image](https://user-images.githubusercontent.com/115739667/234687496-6bf3a95f-4e2f-4b82-af06-282d70922658.png)

4. Click Start cellranger-count

Once the task is running, you will get a notification advising the task is launched

![image](https://user-images.githubusercontent.com/115739667/234668851-447eec40-1403-4917-9ecf-16f3f243a85d.png)

* click on Tasks to monitor the status of your task(s)

![image](https://user-images.githubusercontent.com/115739667/234668953-5669ab2e-eb1a-45ef-a9e5-c354de0f3112.png)

* Once your task is completed (or failed), you will get a new notification
* Go back to your task (by clicking on the task name) where you can see the information of your task including the input and output results

![image](https://user-images.githubusercontent.com/115739667/234684960-d47f680f-1153-49c0-b632-99d6b3d1a54b.png)

* Click on the Output files to view your results

![image](https://user-images.githubusercontent.com/115739667/234685323-7570b03b-cd16-48e2-be05-40f960dc0d82.png)

![image](https://user-images.githubusercontent.com/115739667/234685379-18d7257b-9dfc-4cf5-ad13-211607f53f26.png)

 















	Click on the Output files link to view your results

 
	Expand the outs file, as an example click on the web_summary_html and you will see the Cell Ranger counts results of your task


 



 


Fastql file
 
 

 

 

Only have 2 tasks ( that is normal)

 

 

2 tasks 
•	HA776-s1 L007
•	HA800-S1 L006
•	les fichier vont par 2 voir 3
•	[3:14](https://mcin.slack.com/archives/D0467G7CFDL/p1681758865548579)
•	Les HA776 vont ensemble (mais il pourrais y en avoir un 4eme)
•	[3:14](https://mcin.slack.com/archives/D0467G7CFDL/p1681758877940899)
•	et le HA800 vont ensemble.

*Note* you can have HA800 and HA776 files in a single FASTQ Collection if you do so you will have to select both samples in the --sample field and then 
CBRAIN will launch 2 tasks one for HA800 and one for HA776.