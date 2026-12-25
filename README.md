# Xilinx_Package
This repository contains initial files for xilinx version installation guide and requirements needed while downloading ISE suit on Virtual Box BY Oracle.

**MAC OS currently doesnt support this process of installation so sincerly only windows 10/11 is a valid option for download.

 (Note : This link might get updated soon after maintainance on this Repository) 
 
Click on the following link for access to package & download the zip file.
-> https://drive.google.com/file/d/102iK7owgDWsDufeWd5N6UX7AtfMmSNhh/view?usp=sharing

(Note* : You must open & download using your charusat google account for security reasons.)

-> After the zip is downloaded , make sure you unpack & extract contents in a separate directory which has upto 35 gb of Free space.

-> Open up the following youtube video in another browser throughtout the download process for better understanding of the steps.

-> Youtube Video : https://youtu.be/qVyKWwKMijI?si=2nvqF0ptmocB1gHE

1) Make a folder named : " Xilinx ISE ".

2) Now extract the content of " xilinx_compressed_full_package " in the " Xilinx ISE " folder.

*Note : The folder now should contain 5 different files ie  as follows :

2.1) Xilinx_ISE_14.7_Win10_14.7_VM_0213_1

2.2) CDM212364_Setup

2.3) VC_redist.x64

2.4) VirtualBox-7.2.4-170995-Win

2.5) Xilinx_Unified_2023.1_0507_1903_Win64 

** Follow the steps below for download: (Consider requirements : WINDOWS 11 MOST PREFERED , WINDOWS 10 Might face few issues.)

3) Now You need to download  " VC_redist.x64 " as a first priority ( Run as admin) , once the file downloads , you will be asked to restart your pc for the update to patch. 
Give your system the restart when the installation says you to.

4) Now you need to download the Virtual Box. 
Click (Run as Admin) on the " VirtualBox-7.2.4-170995-Win " , Download the Virtual Box , Don't Make any changes in the Path where it saves or any sort of deviation would lead to other circumstances.
Once the Virtual box is download , click open , Choose Basic mode , or close the manager if not needed.

5) Now you need to download the ISE package , for which follow exact steps below:

   -> click and open the folder named  "Xilinx_ISE_14.7_Win10_14.7_VM_0213_1""

   -> Open the folder named "bin".

   -> Now copy the path from the task bar. Eg : " C:\Xilinx ISE\Xilinx_ISE_14.7_Win10_14.7_VM_0213_1\bin"

   -> Press windows key , open cmd (Run as administrator) .

   -> write the command in cmd :  cd /d "Your own File Path"

   -> Eg  :  cd /d C:\Xilinx ISE\Xilinx_ISE_14.7_Win10_14.7_VM_0213_1\bin

   -> This changes the directory to destined directory in admin mode. Now you need to run another command as follows:

   -> Coppy paste the command and run(Don't copy { } brackets) :  {  validate_virtualization_enabled.bat  }

   -> If the command returns : "Virtualization is Enabled" , You dont need to worry.

   ** In case you failed at this step Dont worry. Follow Step 15 and fix the errors , then follow the process left from step 5 to continue downloading.

6) In the drive , where you have saved " Xilinx ISE". Create a new folder in the same directory named " Xilinx_example_folder". This ensures that after linking the Physical Drive address to the virtual machine , your data read/write happens accurately on both the sides and ALWAYS STORE YOUR TEST PROGRAMS AND PROJECTS IN THE SAME FOLDER FOR THE USAGE.

7) Now once again open the folder : " Xilinx_ISE_14.7_Win10_14.7_VM_0213_1". Now you can find " xsetup " application file. Run as Administrator and start the installation of software.

8) "https://youtu.be/qVyKWwKMijI?si=2nvqF0ptmocB1gHE" move to 8:13 in the video to get more accurate reference & follow the exact steps for downloading except the following :

9) Select directory to share with VM , we have to enter the path to your destined folder location of "Xilinx_example_folder". So that the that directory will be linked to Physical Drive as explained in step 6.

10) Again if the download is successful you have to follow the steps of the video from 10:25 onwards & check how the project navigator works.

11) **Any error caused due to virtualization , is treated in Step 15, so consider fixing it and later follow either step 5 or remaining steps to continue.

12) Note for physical board verification , you need to (run as administrator) the file and download "CDM212364_Setup" for the
Virtual Port COM driver.

13) To check if drivers are working correctly , you can simply go to device manager > universal serial bus controllers or similar > Check for Virtual USB driver or Converter A & Converter B while XILINX is running & Cable is connected to your PC and Board Correctly.

14) Your setup is complete.PLEASE DOWNLOAD THE 3 FILES FROM THIS REPOSITORY :

15) 15.1)"EDGE Board_programming steps".

    15.2)"edge spartan6 dev board user manual v2".

    15.3) "ucf file".

    THESE 3 FILES WILL HELP YOU ONCE AGAIN WITH PHYSICAL SETUP ON SPARTAN 6 BOARD SETUP AND VERIFICATION OF PROJECT. The steps below are only related to error fixing(Virtualization & Bios related).

16) PLEASE USE A VALID CHARUSAT ONLY ACCOUNT TO ACCESS THE ERROR FIX GUIDE.
LINK : https://docs.google.com/document/d/18t8s0CYVx5nhyeNInGuHkk2OkNqRovThyryOmzEexfI/edit?usp=sharing


****************************************************************************************************************************
  V.T. Patel Department of Electronics & Communication Engineering ,CSPIT, CHARUSAT.
****************************************************************************************************************************
  Open-source author : 25EC112 Yuvrajsinh Rathod.
***************************************************************************************************************************
  Credits : Dr. Arpita Patel (arpitapatel.ec@charusat.ac.in).
***************************************************************************************************************************


 

*****************************************END OF README*******************************************************************
 
   

    
