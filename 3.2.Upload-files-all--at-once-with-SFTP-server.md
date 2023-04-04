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