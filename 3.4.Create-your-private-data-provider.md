
Last but not least, you can configure a private data provider only accessible to you. 

To do so, please go to the [NeuroHub Storage](https://portal.cbrain.mcgill.ca/nh_storages) and follow the following steps:
* Click on "Storage Configuration"
* Configure your private Data provider by completing the form on the page. That will allow to set up the connection to a directory located on a remote server or workstation
* Configuration of the SSH key on the host storage: A public SSH key needs to be added to an authorized_keys file on the host server. 
To do so, please copy paste the provided public SSH key into a text file named key.pub.

If you use the nano or pico text editor, please make sure to use the

`-w`  option to prevent the editor from splitting the line of the key. The SSH key must all be in a single long line

Run the following command to add it to the authorized_keys file on the host :
`ssh-copy-id -f -i key.pub username@hostname`

* If you prefer, you can also create directly a `.ssh` directory on your host server, add the `authorized_key` file in `.ssh` and copy the SSH key in that file without using the previous command line.

