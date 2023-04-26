#1. Create YOUR project 

* Select Create Project

![image](https://user-images.githubusercontent.com/115739667/234653949-822300d7-c6da-4857-85d7-f619b7489598.png)
 
A new window will pop up, allowing you to enter the name and description of your project 

![image](https://user-images.githubusercontent.com/115739667/234654394-78fc450c-e41a-4357-8624-770a1e49afa0.png)

* Click Create
* CBRAIN will confirm the creation 
* The new project will be available on your Projects list view
* You can invite others to join your project by clicking on the Edit button

	Upload your file(s) from Compute Canada to CBRAIN 
There are four ways to transfer data in and out of CBRAIN:
1	Transfer files using the Web browser
2	Upload or download files using a SFTP client to a special Data Provider
3	Ask the CBRAIN admins to configure one or several Data Providers directly on a user's machine or at a user's lab.
4	Create your own private data provider
Ultimately, the idea is to set up a Site data provider for Cell Ranger

More information can be found [HERE](https://portal.cbrain.mcgill.ca/doc/manual/uploading.html) :

In the meantime, you can process with the 4th way by creating your own private data provider
Please follow the steps as per below:

STET 1: Go to NEUROHOB -> MAIN PAGE -> STORAGE

 


STEP 2: Create Storage Configuration

 

STEP 3: Configuration of your private data provider



1.	HOSTNAME: this is the server’s name where you are getting the file from. 
In this example I want to move a file from Compute Canada Beluga to the private data provider hosted in CBRAIN
2.	USERNAME of your Compute Canada Account
3.	PATH -> where the file is located in Beluga

 

STEP 4: SSH KEY SET UP

Before saving your configuration, you will need to configure the SSH in your host storage.
A public SSH key needs to be added to the authorized keys of the user on the host. Paste the SSH key bellow in a text file 
•	If you use the nano or pico text editor, please make sure to use the
-w
option to prevent the editor from splitting the line of the key. The SSH key must all be in a single long line
•	Run a command to add it to the authorized keys file on the host, as for an example the below one:
ssh-copy-id -f -i key.pub username@hostname

 

If you prefer, you can also directly create a .ssh directory on your host server, add the authorized key file in .ssh and copy the SSH key in that file without using the previous command line.

 



Now, you can save the configuration by clicking on SAVE CONFIGURATION

 

 

STEP 5 TEST CONFIGURATION & AUTO REGISTER FILES

1.	TEST CONFIGURATION by clicking on the button 
	A message will pop up confirming the configuration is successful

 
 
2.	AUTO REGISTER FILES by clicking on the button will confirm you how many files have been registered

 

You can now go to your Projects, and you will see the new file(s) uploaded under Files

 


	In CBRAIN: Launch Cellranger count task

1	Select your files and create a file list

 

Note: In most cases, more than one file is needed to run your Cellranger project. 
However, if you only use one file, the file creation will not be required. Simply select the file and launch the task as it is.

2	File list creation

 

3	Launch 

Click on the Launch button, select the tool and Launch cellranger count

 



4	Task parameters settings

1.	Choose the data provider to save your results to (for example MainStore)

 


2.	Select your Project

 

3.	Set up your Task parameters (transcription path and FASTQS data and prefix – this section is pending on the final solution of the prefix part)

 


4.	 Click Start cellranger-count

	Once the task is running, you will get a notification advising the task is launched

 

	From there, click on Tasks to monitor the status of your task(s)


	Once your task is completed (or failed), you will get a new notification
	Go back to your task (by clicking on the task name) where you can see the information of your task including the input and output results

 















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