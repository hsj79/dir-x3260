Open Source Software Code Test Procedure

1. Firmware: V1.00B09

2. Contents:
	Please login a normal user such as john, and copy the GPL file to the folder ~/
	Copy the file "DIR-X3260_A1_V1.00B09_GPLCode_20211026.tar.gz" to your system and put it in "~/".
	Untar Open Source Software "DIR-X3260_A1_V1.00B09_GPLCode_20211026.tar.gz", you will get the following files.
	Use command:
	# cd ~/
	# sudo tar -xzvf DIR-X3260_A1_V1.00B09_GPLCode_20211026.tar.gz
	
	a) DIR-X3260_GPL_Release: The source tree directory.
	b) README.txt: Instructions of building firmware.
	c) SoftwareLicenseDeclaration.pdf: Open Source Software Licenses list.
	d) LICENSE.txt: Open Source Software Licenses file.
	e) Update_prepare: Some image of update guide step.
	f) support_blt_compile.txt 	: use to prepare the bluetooth module environment.
	g) gn: the gn toolKit used to compile bluetooth module.
	f) upgrade.txt:the way to install the FW you compiled.

3. How to install the system?
	a) The compile environment we used is Ubuntu 18.04.3 LTS with i5 64bit CPU in VMware.
	   
	b) Make sure the system time of the compilation OS is same with real time.

4. How to make?
    Above all, make sure that you can access to the Internet. You may need to choose a Download Server in the "System Settings->Software & Updates" window depends on your country area.
	a) When the system installation is complete we need to install the compiler tool chain and make Open Source Software file,
	   you can follow the steps below.Please refer the Update_prepare file first.
	   1) Install the compiler tool chain.
	      Use command:
	      # sudo apt-get update
	      # sudo apt-get upgrade
	      # sudo apt-get install g++ zlib1g-dev libncurses5-dev gawk libssl-dev git-core
		  # sudo apt-get install make
		  #	sudo apt-get install make-guile
	   2) prepare the compile env for bluetooth module 
			do as support_blt_compile.txt 

	   3) Make Open Source Software.
	      Use command:
		  # sudo rm -rf /bin/sh
		  # sudo ln -s /bin/bash /bin/sh
		  # cd ~/
		  # sudo chmod 777 DIR-X3260_GPL_Release -R
	      # cd DIR-X3260_GPL_Release/MTK7621_AX1800_BASE/
	      # make option
		  # make defconfig ;make V=s
		  
	b) After make successfully, the final image is under directory: ~/DIR-X3260_GPL_Release/MTK7621_AX1800_BASE/vendors/DIR-X3260/images/DIR-X3260_A1_V1.00B09_ulmage.bin

5. How to install?
	a)
	Please upgrade according to the guidance document named "upgrade.txt"
		
6. The statement of compressed files :
	The source code directory DIR-X3260 _GPL_Release/dl/ stores the openWRT open-source code packages, most of them are compressed files.
	If you want to see the license information, you can manually run the file "decompress.sh", which can decompresse all the files into DIR-X3260_GPL_Release/MTK7621_AX1800_BASE/dl
	Use command:
	# sudo chmod 777 ~/DIR-X3260_GPL_Release -R
	# cd ~/DIR-X3260_GPL_Release
	# sudo chmod 777 decompress.sh
	# ./decompress.sh

7. notice
        Your client host name cannot contain Chinese characters. Otherwise, you cannot log in to the management page.

