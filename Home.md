# **Welcome to the CBRAIN User Guide!**

<p align="center"><img src="https://user-images.githubusercontent.com/115739667/226413035-88c8f252-6892-42fe-9b23-ef3bc8dc2bef.png">
</p>

What if you are in New York, want to process data from a Toronto cluster and run a task in Germany?
What if that's something you can actually do today in a very short time?
[CBRAIN](https://cbrain.ca/) can make that happen for you! _* to be removed *?_

The CBRAIN component of NeuroHub allows researchers to analyze datasets via standardized and validated pipelines accessible through a distributed web-based computing platform. It offers a friendly, easy-to-use web interface for running command-line scientific pipelines and tools on High-Performance-Computing resources.

This manual is intended to provide a guide to walk through every step of your research. CBRAIN simplifies ways to access, store, process and share data with your _team/community_. This HCP (High-Performance Computing) web platform has been developed with support from [CANARIE](http://www.canarie.ca), in professor [Alan Evans'](http://mcin-cnim.ca/people/alans-cv/) lab at [the McConnell Brain Imaging Centre](http://www.mcgill.ca/bic/research-0#ACE%20Lab) and the McGill Centre for Integrative Neuroscience ([MCIN](http://mcin-cnim.ca)), at [McGill University](http://www.mcgill.ca/).
CBRAIN is a simple user interface with no computer programming expertise required. All you need is a web browser (recent versions of Firefox, Safari or Chrome, Internet Explorer) without the need to install any specialized software.

## Table of contents
#### 1. [[Let's start!]]

#### 2. [[Create a project]]

#### 3. [[Upload files]]
   1. [[Upload files one by one]]
   2. [[Upload files all at once with SFTP server]]
       * [Method 1: Filezilla or another GUI SFTP Client](Upload-files-all-at-once-with-SFTP-server#method-1-filezilla-or-another-gui-sftp-client)
       * [Method 2: Command line SFTP](Upload-files-all-at-once-with-SFTP-server#method-2-command-line)
       * [Common part: Move Files from Temporary Storage SFTP Server to Data Provider](Upload-files-all-at-once-with-SFTP-server#common-part-move-files-from-temporary-storage-sftp-server-to-data-provider)
   3. [[Request for a Site Data Provider]]
   4. [[Configure a private data provider]]

#### 4. [[Launch Task]]

#### 5. [[Task Status]]

#### 6. [[Task Results]]

#### 7. [[Download files]]
   1. [[Download files one by one using Web Browser]]
   2. [[Download files all at once with SFTP Server]]
       * [Method 1: Filezilla or other GUI interface SFTP client](Download-files-all-at-once-with-SFTP-Server#method-1-Filezilla-or-other-gui-interface-sftp-client)   
       * [Method 2: Command line SFTP](Download-files-all-at-once-with-SFTP-Server#Method-2-Command-line-SFTP)
       * [Common part: Delete your data from the temporary storage SFTP Server](Download-files-all-at-once-with-SFTP-Server#Common-part-Delete-your-data-from-the-temporary-storage-SFTP-Server)

#### 8. [[Visualization]] 

The ability to visualize the raw and derivative data online is a key component as it facilitates rapid and collaborative quality control and preliminary evaluations. An online visualization tool increases workflow efficiency, as it alleviates the need to download the data on the local workstations. Also, this ability enables easy comparison and integration of data analyzed through different pipelines.

       ####Method

CBRAIN provides visualization for different generic data formats such as text, JSON, CSV,  MP3, MP4 and some more specific data like NIfTI, MGH/MGZ and MINC (viewable by using BrainBrowser[4]). Historically, the ability to visualize data was only available for files stored as files in CBRAIN (a.k.a: SingleFile). But as soon as the file was part of a folder (a.k.a: FileCollection) it was not possible anymore to visualize the data.
NeuroHub has made the UK Biobank dataset available in BIDS format where every UK Biobank subject is stored as a BIDS entry.
Since every subject is represented by a folder with multiple files (a.k.a: FileCollection), CBRAIN was not able to provide a viewer for the files inside of a subject.
CBRAIN now has a **SubViewer mechanism**, this mechanism allows it to display the content of a file part of a FileCollection if a viewer is available for this type of data. It also comes with the ability to show the outcome of an increasing number of pipelines as fMRIPrep, TractoFlow, CellRanger that produce HTML output as part of the output FileCollection. 
Moreover, if a file within a FileCollection is not too large it can be downloaded directly from the Browser (without using a SFTP transfer) (https://github.com/aces/cbrain/pull/1148).
The last addition on the visualization side is the ability to use the overlay capacity of BrainBrowser. BrainBrowser allows you to overlay two files, for example to display a mask on top of a brain. Now, when a FileCollection contains multiple files viewable by BrainBrowser, the user will be able to select one file and then to select another one to overlay.  


#### 9. [[Available Tools and Datasets]]
   1. [[Available Datasets]]
   2. [[Available Tools]]

#### 10. [[Tool integration with Boutiques or Scientific tool integration in CBRAIN]]

#### 11. [[Help and User Support]]

#### 12. [[Tool inventory]] 
   * [[BraTSPIpeline]]
   * [[CELLRANGER COUNT]]
   * [[fMRI prep]]
   * [[Oxford ASL]]
   * [[SimpleFileExtractor]]
   * [[TAPAS PhysIO]]       

#### [[Acknowledging CBRAIN]]

