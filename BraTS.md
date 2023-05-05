BraTS Toolkit is a holistic approach to brain tumor segmentation 

* Select _Create Project_

<kbd>![image](https://user-images.githubusercontent.com/115739667/234963069-b12b289b-43aa-4f52-8bb6-71a9d6096e5a.png)</kbd> 

A new window will pop up, allowing you to enter the name and description of your project 

<kbd>![image](https://user-images.githubusercontent.com/115739667/236532750-3ce8d79f-e120-4bf1-bdd8-060d5d1dfb3e.png)</kbd>

* Click Create
* CBRAIN will confirm the project creation 
* The new project will be available on your Projects list view
* You can invite others to join by clicking on _Edit_ 

<kbd>!<img width="1425" alt="Screenshot 2023-05-05 at 1 57 51 PM" src="https://user-images.githubusercontent.com/115739667/236533564-0f306842-d890-4897-a021-28c3a6e8846a.png"></kbd>

<kbd>![image](https://user-images.githubusercontent.com/115739667/236534186-6e4f3c94-fba2-4182-84f2-4c8a94df31e3.png)</kbd>

## 2. Upload your file(s) to CBRAIN 

There are four ways to [Transfer data](How-to-Transfer-files) in and out of CBRAIN:
* Transfer files [one by one](Upload-files-one-by-one) using the Web browser (works only for small files)
* Upload or download files using a [SFTP](Upload-files-all-at-once-with-SFTP-server) client to a special Data Provider
* Ask the CBRAIN admins to configure one or several Data Providers directly on a user's machine or at a user's lab.
* [[Configure a private data provider]]

## 3. Launch BraTS task

1. Select your input files

Input requirements: 
* One of the 4 structural MRI images (T1, T1CE, T2, FLAIR), preferably in NIfTI format
* DICOM (to confirm)

![image](https://user-images.githubusercontent.com/115739667/236532203-1e5d1668-84e6-4af0-9f65-b6d99966fc87.png)

 * Launch 

Click on the Launch button, select the tool and execution server then **Launch cellranger count**

<kbd>![image](https://user-images.githubusercontent.com/115739667/235201113-2ad66f5e-c9dc-4f4c-af5f-ec6d3342579a.png)</kbd>

* Task parameters settings

1. Choose the data provider to save your results to (for example MainStore)
2. Choose your project
3. Set up your Task parameters (transcription path and FASTQS data and prefix)

<kbd>![image](https://user-images.githubusercontent.com/115739667/234977064-6ffa608f-52ba-4930-858f-ed6d6db3343e.png)</kbd>

4. Click Start cellranger-count

Once the task is running, you will get a notification advising the task is launched
