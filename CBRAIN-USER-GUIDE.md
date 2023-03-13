
<a name="introduction" />

## Introduction

This manual is intended to provide a friendly guide to walk with you through every step of your research journey. CBRAIN will simplify ways to access, store, process and share data with your community. CBRAIN has been developed with support from [CANARIE](http://www.canarie.ca), in professor [Alan Evans'](http://mcin-cnim.ca/people/alans-cv/) lab at [the McConnell Brain Imaging Centre](http://www.mcgill.ca/bic/research-0/ace-lab-evans) and the McGill Centre for Integrative Neuroscience ([MCIN](http://mcin-cnim.ca)), at [McGill University](http://www.mcgill.ca/).
CBRAIN is a simple user interface with no computer programming expertise required. All you need is a web browser (recent versions of Firefox, Safari or Chrome, Internet Explorer) without the need to install any specialized software.

## Table of contents

1. [Let's start!](1.0.Let's_start!)
2. [Create a project](2.0.create_a_project)
3. [Transfer files](#upload_files)
    1. [Upload files one by one using Web Browser](#3.1)
    2. [Upload files all at once using  SFTP server](#3.2)
       * [Method 1: Filezilla or another GUI SFTP Client](#method_3_1)
       * [Method 2: Command line](#method_3_2)
       * [Common part: Move Files from Temporary Storage SFTP Server to Data Provider](#common_part_3)
    3. [Request for a Site Data Provider](#3.3)
    4. [Create your private Data Provider](#3.4) 
4. [Launch Task](#start_task)
5. [Task Status](#check_progress)
6. [Task Result: the output](#viewing_output)
7. [Download output files ](#downloading_output)
   1. [Download files one by one using Web Browser](#7.1)
   2. [Download files all at once using SFTP Server](#7.2)
       * [Method 1: Filezilla or other GUI interface SFTP client](#method_7_1)
       * [Method 2: Command line SFTP](#method_7_2)
       * [Common part: Delete your data from the temporary storage SFTP Server](#common_part_7)
8. [Available Tools and Datasets](#Available_Tools_data)
   1. [Available Datasets](#8.1)
   2. [Available Tools](#8.2)

9. [Help and technical support](#help)
10. [Citation](#citation)

<a name="get" />

## 1. Let's start!

<a name="getting_account" />

#### i. Get an account

First and foremost,  you will have to get an account! To do so, please follow the steps below to request an account:

1. Go to [www.neurohub.ca](https://neurohub.ca/)  
2. Click on “**Portal**” in the upper right corner 
![](https://github.com/neurohub/neurohub_documentation/blob/master/images/Portal%20screen%20shot.png)
3. You will land on the [Portal information page](https://portal.neurohub.ca/neurohub)  
4. Click on “**REQUEST AN ACCOUNT**”:
![Request an account page](https://user-images.githubusercontent.com/115739667/200424532-5cb4f6a0-0c27-4db3-8301-40b913f47b1c.png)
6. Fill in the registration form using your institutional email address and click on “**REQUEST AN ACCOUNT**”: ![](img/register.png)  
7. You will receive an email; click on the link to confirm your email address  
8. Wait until you receive the approval of your account via email  
9. You will receive your username and your temporary password to log in. Click on the link and log in to the [CBRAIN](http://www.cbrain.ca/) component of NeuroHub and change your temporary password:
![](img/cbrain_login2.png) 

After completing these steps, everything necessary should be set up and you will be ready to explore CBRAIN!  

Once successfully registered, you can access the portal [HERE](https://portal.neurohub.ca).

<a name="workflow" />

#### ii. CBRAIN workflow

When running your task(s) in CBRAIN, the typical data workflow will be the following:

* Upload your files 
* Launch a task (e.g. "Diagnostics") on your file(s)
* Examine your processed output files 
* Download or view directly your output files on the browser 

<a name="uploading_downloading" />

#### iii. Four ways of Uploading/Downloading Files in CBRAIN
* If you just have a few files, you can upload the files one by one using the web browser.
* If you have many files or file(s) greater than 500 Mb, it will be easier to upload them all at once using a SFTP server.
* Ask the CBRAIN admins to configure one or several Data Providers directly on a user's machine or at a user's lab.
* Create your own private data provider

You can find detailed information on the [Data transfer tutorial](https://portal.cbrain.mcgill.ca/doc/manual/uploading.html)

**Note**: The typical workflow steps in CBRAIN are different depending on which way you choose, as explained in sections [3.1](#3.1) and [3.2](#3.2) (uploading) or sections [7.1](#7.1) and [7.2](#7.2) (downloading).

This guide explains how to carry out the steps of typical data workflow in the order listed above using either method for transferring files and using "Diagnostics" as an example of a task which can be carried out in CBRAIN.

<a name="create_project" />

## 2. Create a project

Within a project, you can upload and analyze data, as well as invite other researchers to collaborate with you on your data. A project can either be publicly available or private. Please follow the steps below to learn how to create a project.

* Log in to [CBRAIN](https://portal.cbrain.mcgill.ca/)
When you log in you are sent to the project summary page.  A project is a storage space unit for your files and tasks.  You can either open an existing project by clicking on it or create a new one.
* Click on "Create Project"

![image](https://user-images.githubusercontent.com/115739667/222529995-1020953a-9196-4755-a318-57250609eaeb.png)
![image](https://user-images.githubusercontent.com/115739667/222529129-3ff83dae-ebfe-420f-8c1a-ff11796e8f6b.png)
 
* After the new project has been created, a list of all projects is shown in "Button View".
  * Projects are colour coded according to whether each project is Personal (blue), Shared (green), Site (purple), Public (brown) or  All (white).
  * In this case, the "Example" we created is Personal (blue).

![image](https://user-images.githubusercontent.com/115739667/222528874-67d37bdf-e3b7-4fc7-a2d9-48c6ece416da.png)

<a name="upload_files" />

## 3. Upload files

As mentioned before, you have 4 different ways to upload your files depending on the number or size of files you need for your project that will be stored on one of CBRAIN's data providers.

**Data Providers - Network Storage Space**: The files in CBRAIN are stored in a "Data Provider", which is a network storage space for files on a computer. This could be on your own computer or on another computer you connect to using CBRAIN.

<a name="3.1" />

<img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50"> _Note: you can not upload a file with a name already in use, you will get an error message advising the same._

#### i. Upload files one by one using Web Browser

If you only have a few files to upload, you may simply upload them one by one:

* Click on the project you created where you want files to go
* Click on "Upload File"
![image](https://user-images.githubusercontent.com/115739667/222531369-ced896d9-6658-4203-b8de-7d15aa3698c9.png)
* Select files to upload
* You have the option of uploading zipped (archived) files and extracting them
* There is a memory limit of 400 MB per file - if you exceed this, use SFTP server (go to section [3.2](#3.2))
![image](https://user-images.githubusercontent.com/115739667/222532509-23171b6f-7346-4e37-b973-e3e1cb23c6a7.png)
* Repeat the upload procedure for each file
* Continue until all files have been uploaded to the project

<a name="3.2" />

#### ii. Upload files all at once using  SFTP server

If you have many files or files greater than 500 mb, please follow one of the 2 methods to upload them all at once.

<a name="method_3_1" />

###### Method 1: Filezilla or another GUI SFTP Client

If you are using Mac, Windows or Linux/Unix Operating systems, we recommend that you use Filezilla or another graphical user interface SFTP Client to transfer files.

* **Instructions for Filezilla:**
  * Download and install Filezilla on your computer
  * Select "File" menu, then click on "Site Manager"
  * Select "New Site"
  * Under "General Tab" in "Site Manager"
    * Enter hostname: ace-cbrain-1.cbrain.mcoill.ca
    * Enter port number: 7500
    * Select Server Type: SFTP - SSH File Transfer protocol
    * Select Logon Type: NORMAL
    * Enter the username and password for your CBRAIN account
![image](https://user-images.githubusercontent.com/115739667/220480875-4e003254-570a-401e-adc3-598176fb134a.png)  
* Under "Advanced" tab in "Site Manager"
    * Select "Bypass proxy"
    * Click connect

![image](https://user-images.githubusercontent.com/115739667/220480672-42631307-22a7-41b4-bbe3-e148b6a5066b.png)
  * Files on your local computer are listed on the left
  * Files on the remote computer are listed on the right
    * Files may be dragged to move them to and from the remote and local computers
    * Options for managing files are displayed by selecting the file and right clicking on the file
![image](https://user-images.githubusercontent.com/115739667/220482265-d5b6a2ad-3d1b-4270-b996-47a864da5b5d.png)

<a name="method_3_2" />

###### Method 2: Command line

It is very convenient to use a graphical user interface SFTP Client as described above.  However, you also have the option of performing these operations at the command line.

Command-line users of MacOS X or Linux can connect using this sftp command, for instance:

unix% sftp -o port=7500 myusername@ace-cbrain-1.cbrain.mcgill.ca

Once your data files are uploaded, you need to register them into CBRAIN to be available for processing. 

<a name="common_part_3" />
 
#### Common part: Move Files from Temporary Storage SFTP Server to Data Provider

At the very top of all CBRAIN pages is a link called _Resources_ which expands into a list. In that list, click 'Data Providers'. 

![data provider](https://user-images.githubusercontent.com/115739667/222544801-b1314dff-75d0-4a54-9cad-7bbbbdc1cee6.png)

This will show a list of Data Providers you have access to. The two special Data Providers SFTP-1 and SFTP-2 will be listed and each will be provided with a 'Browse' link. Click the 'Browse' link, which will get you to one of these pages:

![image](https://user-images.githubusercontent.com/115739667/221960793-abea36f5-b841-4bf7-86dc-0e628ce97d19.png)

* Move Files from Temporary Storage SFTP Server to Data Provider
  * Click on "Resources", drop down menu to "Data Providers"
[[/interface-guides/user-guides/images/go_to_dp.png]]
  * Click on "Browse" to the right of your "Data Provider"
[[/interface-guides/user-guides/images/go_browse.png]]
  * You should see a list of files you already uploaded
  * Check boxes for all files
  * If the file format is not automatically detected correctly (e.g. "TextFile"), fix this by selecting the file format with the drop down menu under "Type" (click on "All files as…").
[[/interface-guides/user-guides/images/browse.png]]
* Move your files from the temporary server to "MainStore":
  * Click on "Register Files" tab
  * Choose project where the files will go (e.g. "Example")
  * Select "Move the files to Data Provider"
  * Choose Data Provider where the files will go (e.g. "MainStore")
  * Click "Register the files"
[[/interface-guides/user-guides/images/register.png]]
  * Note that if you register a large number of files, this can take some time

#### iii. Request for a Site Data Provider

For users or groups that plan to shuffle really large amounts of data into CBRAIN, the previous two options might still be too cumbersome. A third option is available by contacting the CBRAIN admins to install your own Site Data Provider. The process is simple and only requires a standard LINUX or Mac OS X computer at your site. It can also be done entirely using a standard UNIX user account, root access is not necessary. The advantages of having your own Data Provider are:
you can simply place files in a local directory and register them in CBRAIN without having to copy them anywhere else;
CBRAIN tasks will fetch the files directly from your computer, and send back the results of running tasks directly there too
Can be shared with other users/groups.

#### iiii. Create your private data provider

Last but not least, you can configure a private data provider only accessible to you. To do so, please go to the [NeuroHub Storage](https://portal.cbrain.mcgill.ca/nh_storages) and follow those steps:
Click on "Storage Configuration"
Configure your private Data provider by completing the form on the page. That will allow to set up the connection to a directory located on a remote server or workstation
Configuration of the SSH key on the host storage : A public SSH key needs to be added in an authorized_keys file on the host server. To do so, please copy paste the provided public SSH key in a text file named key.pub
If you use the nano or pico text editor, please make sure to use the

-w

option to prevent the editor from splitting the line of the key. The SSH key must all be in a single long line
Run the following command to add it to the authorized_keys file on the host :
ssh-copy-id -f -i key.pub username@hostname
If you prefer, you can also create directly a .ssh directory on your host server, add the authorized_key file in .ssh and copy the SSH key in that file without using the previous command line
<a name="start_task" />

## 4. Launch Task 

Once the files are uploaded in the project of your interet, you will be able to process the data by launching tasks in CBRAIN.

* Select the project you created
* Click on "Files" tab
* Select the files needed for the task you are going to run. Please note you can search files by name, use the filters availalble to select the files,  for example by File type,  or create a custom filter.
**Note**: The filter will remain in effect until you clear it, so you may think that files are missing if you forget that it is there. If you want to remove the filter, click on "Clear" link next to "Active Filters".
* Select all the files you want to run a task on

![image](https://user-images.githubusercontent.com/115739667/223187261-2e26d337-6cdb-4b2e-9ca5-b743ea9ce374.png)

* Click on "Launch"
* Select the Tool you want to run
* Select the Server & version of your choice from the drop down menu
**Note**: Once you choose a server, you will get a message with approximate time that it might take to start running. You may choose to switch to a different server if the time estimate is too long.
![image](https://user-images.githubusercontent.com/115739667/223189816-c02bcfe8-e7ae-48d5-8fe1-f83144e4544f.png)

* Click "Launch _tool_"

This will then take you to a page that will allow you to set input options for the selected **Tool**. 
You will see the following sections:
   * **Task Control** - This contains parameters that are used to control the running of the tool. 
First, you have to select where you would like to **save yours results**.  By default, this is set to the data provider "MainStore", but you are able to save them anywhere in the ecosystem that you have access.  
Then you will have to set the **project** to run the job. You can add a brief description of the job, as notes particular to the task you are running for future reference.
   *  **Preset Management** - By default this section is hidden, and allows you to have preset configurations stored and recalled for future reference. 
   *  **Task Parameters** - Finally, this is the section of the page that will allow you to set the input parameters for your task.  This section will change depending on the tool that you run. 

![image](https://user-images.githubusercontent.com/115739667/223193238-f85c3463-cf09-42a4-b87b-52d457eef8b4.png)

Click on the start button at the bottom of the page and the processing will START!

  * New task processing

This will take you to the Tasks list, where you can see all of the tasks that you have started, are currently running, or have completed in the past. The task list is where you will get all the informations of your Tasks such as the execution server, the status, the time submitted, the last update etc..

![image](https://user-images.githubusercontent.com/115739667/223223958-10227133-a798-4a63-a6d6-5a57c5dcf764.png)
<a name="check_progress" />

## 5. Task Status

* You can continuously check the Task page to monitor the status of your task(s)
![image](https://user-images.githubusercontent.com/115739667/223229497-742b868f-9a74-45f6-ba42-08aaafe9bf3c.png)

![image](https://user-images.githubusercontent.com/115739667/223230228-5e4532e8-74b6-4124-8b0b-3e84cb2b45f1.png)

* **Troubleshooting errors - Check the Log Information**: As a task is running, the log information is generated. If there are red error messages and the task did not complete,  click on the task name to check the log information to see what happened.

![image](https://user-images.githubusercontent.com/115739667/223230970-69f7445e-5df4-41b2-961f-355484441d49.png)
   * Scroll down to see log information - the following is an example of part of the log (not all lines are shown).
![image](https://user-images.githubusercontent.com/115739667/223544494-f4b995ad-83bf-49ab-9927-28f8dce3d01e.png)

<img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50"> **Trigger Error Recovery/ Retry failed** If a task fails, you can try to recover the error from the task itself or from the project page:
 * Steps for Trigger Error Recovery:
    * Click on "Projects" menu, then name of project.
    * Click on "Tasks" tab, then check box to select failed task.
    * Click on "For Failed Tasks", then _Trigger Error Recovery_

![image](https://user-images.githubusercontent.com/115739667/223804587-e3e65604-e134-41d5-b97e-32ac038e3cd6.png)

 * Steps for Retry failed:
    * Click on the task tab 
    * Click on the specific task you want to restart
    * Click on  _Retry failed_

![image](https://user-images.githubusercontent.com/115739667/223545962-798b6ca5-b384-47d6-ae9c-a68397eafe40.png)

If this does not resolve the issue, the problem is likely with the input files.

<img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50"> **For Completed Tasks** If for some reasons, you would like to restart a completed task on, you can do the same using the Completed Tasks feature.

* Steps for Completed tasks:
    * Click on "Projects" menu, then name of project.
    * Click on "Tasks" tab, then check box to select the task.
    * Click on For _Completed Tasks_

![image](https://user-images.githubusercontent.com/115739667/223806305-1819d6dd-303b-4f49-9730-5c7851c12fb4.png)

Same as for the failed task, you can restart a completed task at the task level by clicking on the task name and select the Restart option of your choice

![image](https://user-images.githubusercontent.com/115739667/223812725-96f77fc9-b5ad-484a-b77a-05b54947a591.png)


**<a name="viewing_output" />**

## 6. Task result: the output

To see the results of your task, please go the Tasks tab from your project page.
* Click on that specific task name to open it

![image](https://user-images.githubusercontent.com/115739667/223525572-bab49dda-5d36-4b8e-80d4-33003fa2c9ed.png)

* The ouptput results will show up on the page

![image](https://user-images.githubusercontent.com/115739667/223526153-38576e78-4631-4b32-b55a-9b957daf69a2.png)
<a name="downloading_output" />

`add section volume /surface viewer`

## 7. Download output files

If needed, you have the option to download your outputs.
The same way you did to upload your files, you can follow the same procedure described in Section [3](#upload_files) ). You will be able  to download files one by one if you just have a few files (Section [7.1](#7.1)), or if you have many files, to download them all at once (Section [7.2](#7.2)).

<a name="7.1" />

#### i. Download files one by one using Web Browser

* Click on "Projects" menu, then click on name of project
* Click on "Files" and select the file(s) you want to download
* Click on "Download"

<a name="7.2" />

#### ii. Download files all at once using SFTP Server

* Select the file(s) you want to download (1)
* Click "copy"

![image](https://user-images.githubusercontent.com/115739667/224405424-79d94315-c2c6-42ea-adc4-a3811f9345db.png)
* Select a SFTP data provider in this case "SFTP-1" from drop down menu 
* Click "copy"

![image](https://user-images.githubusercontent.com/115739667/224405613-117c400a-c0f4-4f14-a332-c289ad8aeb61.png)

<a name="method_7_1" />

###### Method 1: Filezilla or other GUI interface SFTP client

* Open Filezilla (or other) application
* Use same SFTP settings as before (section (#3.2)), but transfer files in the opposite direction
*Drag/drop files from SFTP-1 to your computer

<a name="method_7_2" />

###### Method 2:  Command line SFTP

Use commands to change to the right directory and download files:
* cd < directory_name_to_download_files >
* sftp -o port=7500 myusername@ace-cbrain-1.cbrain.mcgill.ca 
* get -r *

**Note**: depending on your system, you may get an error message if you try to download files that haven’t been archived using get -r *. If this is the case,  go to "File Management", and click on
**"(Un)Archive" to archive files. This is a toggle switch, meaning that if a file is unarchived it will archive it, and vice versa. Once archived, copy it to the SFTP server. Then do the following:
* cd < directory_name_to_download_files >
* sftp -o port=7500 myusername@ace-cbrain-1.cbrain.mcgill.ca
* get */*.tar.gz

<a name="common_part_7" />

###### Common part: Delete your data from the temporary storage SFTP Server

* Click on "Resources" and drop down menu to "Data Providers"
[[/interface-guides/user-guides/images/go_to_dp.png]]
* Click on "Browse" to right of your Data Provider (e.g. SFTP-Brainstorm)
[[/interface-guides/user-guides/images/go_browse.png]]
* Check boxes for all files that you want to delete and click "Delete Files"
[[/interface-guides/user-guides/images/delete_files.png]]

<a name="Available_Tools_data" />

## 8. Available Tools and Datasets 

An overview of all available tools and datasets offered by CBRAIN can be found [here](https://portal.cbrain.mcgill.ca/available).

<a name="8.1" />

# Available Datasets

Please notet that not all of Datasets are available to all users and will depend if the dataset is open or with controlled access as established by the ethics and data governance associated with the data collection for the specific study.

![](https://github.com/neurohub/neurohub_documentation/blob/master/images/neurohub-datasets-20220927-01.png)

![](https://github.com/neurohub/neurohub_documentation/blob/master/images/neurohub-datasets-20220927-02.png)

<a name="8.2" />

# Available Tools
 
Same as for the Datasets, not all tools are available to all users depending on the tool and version of release.

![](https://github.com/neurohub/neurohub_documentation/blob/master/images/neurohub-cbrain-tools-20220927-01.png)
![](https://github.com/neurohub/neurohub_documentation/blob/master/images/neurohub-cbrain-tools-20220927-02.png)
![](https://github.com/neurohub/neurohub_documentation/blob/master/images/neurohub-cbrain-tools-20220927-03.png)
![](https://github.com/neurohub/neurohub_documentation/blob/master/images/neurohub-cbrain-tools-20220927-04.png)
![](https://github.com/neurohub/neurohub_documentation/blob/master/images/neurohub-cbrain-tools-20220927-05.png)

## 9. Help and technical support
**Methods for Getting Help**:
* There are "Help" buttons at many places on the on-line system.
*** For descriptions of different tools and their parameters, go to "Resources" menu and click on "Tools".
*** There is a "Help" screen for a particular task, whenever you launch a new task.
*** If you have any questions about using CBRAIN or comments on this guide, you can email support:
**cbrain-support.mni@mcgill.ca.**

<a name="citation" />

## 10. Citation
If you use CBRAIN to process data, please cite the following publication:
[Sherif T, Rioux P, Rousseau M-E, Kassis N, Beck N, Adalat R, Das S, Glatard T and Evans AC (2014) CBRAIN: a web-based, distributed computing platform for collaborative neuroimaging research. Front. Neuroinform. 8:54. doi: 10.3389/fninf.2014.00054](http://journal.frontiersin.org/article/10.3389/fninf.2014.00054/abstract)


**Note**: original author of this user guide is Athena Buckthought