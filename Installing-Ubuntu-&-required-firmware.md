# 1. Installing Ubuntu Desktop
## 1.1. Downloading Ubuntu and making live USB
1) Download the latest LTS (long-term support) version of Ubuntu from https://ubuntu.com/download/desktop. Save the ISO file on your computer (not on a flash memory).
2) Download Rufus to make a live USB from https://rufus.ie/en/.
3) Now, open Rufus and attach your flash memory. In Rufus, click on Select and choose the downloaded iso file. Also, select GPT for “Partition scheme” and UEFI for “Target system”. Then, click on START. If you see a window asking you how to write the image, click on “Write in ISO image mode (Recommended)”. 
NOTE: All the data on the flash memory will be deleted through this process.
4) When you see “Ready” in Status section, you can click on “Close” and restart your computer to commence installing Ubuntu.
(Section 1.1 is inferred from https://itsfoss.com/create-live-usb-of-ubuntu-in-windows/)
## 1.2. Installing Ubuntu on an external hard drive
NOTE: When you install Ubuntu on an external hard drive, you can have a portable Ubuntu and just. Your external hard drive and computer should support USB3.
1) When the computer is starting, press Esc key (for ASUS laptops). Then from the “boot driver”, choose “UEFI: name of your flash memory”. UEFI is specification that defines a software interface between an operating system and platform firmware.
2) Follow the instructions on step-by-step (select your external hard drive instead of flash memory mentioned on this page):
 https://www.fosslinux.com/10212/how-to-install-a-complete-ubuntu-on-a-usb-flash-drive.htm
Note: Don’t install Ubuntu on a flash memory because it will get so hot and causes some overcurrent issues.
Note: I assigned 100 Gigabytes of my external hard to FAT32 and 100 Gigabytes of it to EXT4 for Ubuntu at the partitioning step mentioned on the above website.
3) At the end, restart the computer. When the computer is starting, press Esc key (for ASUS laptops). Then from the “boot driver”, don’t choose any “UEFI” and just choose your hard drive name to start Ubuntu.
Note 1: Ubuntu uses LibreOffice as Office in Windows. However, LibreOffice doesn’t have Times New Roman and some other fonts by default. So you should add these fonts to LibreOffice. Follow the instructions of this clip to do so: https://www.youtube.com/watch?v=pi4lI5AqMww
Note 2: To number the headings of a whole document in LibreOffice, we should click on Tools then on Chapter Numbering. Then you can assign Level 1 to heading 1, Level 2 to heading to and so on. Then click on Insert then on Cross-reference to cite the headings.
## 1.3. Partitioning the rest of hard drive
Now we should partition the rest of the external hard drive to use it to save your files.
1) On windows, install EaseUS Partition Master software.
2) Click on “unallocated” part of your external hard and then click on Create at the right side. 
3) Assign this remaining space as NTFS to store your data by choosing File system as NTFS and click on OK. Afterward, click on “Execute Operations”.
Note: Windows can just recognize FAT32 and NTFS file system to store data.
# 2. Installing Gazebo
1) Go to http://gazebosim.org/.
2) Click on Download icon. Then on Debian icon. 
3) Copy the download script and paste it in Terminal to download and install Gazebo.
(You can find Terminal by searching it in your Applications)
# 3. Installing PX4 Firmware (PX4-Autopilot)
Install the firmware step-by-step according to the official clip on: 
https://docs.px4.io/master/en/dev_setup/dev_env_linux_ubuntu.html
# 4. Running Gazebo with PX4 Firmware (PX4-Autopilot)
Now, you have Gazebo and PX4 Firmware installed on your Ubuntu.
1) Open PX4 Firmware through writing cd Firmware in Terminal.
(On PX4 website, it is mentioned to use cd/path/to/PX4-Autopilot as the PX4 repository, but be aware that cd/path/to/ is just a symbol of a path to Firmware of PX4-Autopilot which is cd Firmware)
2) Then write make px4_sitl gazebo in Terminal.
(Section 4 is inferred from: https://docs.px4.io/master/en/simulation/gazebo.html)
# 5. Installing QgroundControl and Running it with Gazebo and PX4 Firmware and creating a plan
## 5.1. Installing QgroundControl
Through QgroundControl, you can plan the desired path for your drone visually and run your simulation with Gazebo and PX4 Firmware.
1) go to  http://qgroundcontrol.com/ and click on download icon.
2) Write the following commands mentioned on the above website for Linux Ubuntu in Terminal, one-by-one and press Enter.
sudo usermod -a -G dialout $USER
sudo apt-get remove modemmanager -y
sudo apt install gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl -y
3) Click on the hyperlink of “1. Download QgroundControl.AppImage.” on the website to download the file.
4) Now, open Downloads file of your computer and check file “QgroundControl.AppImage” to be there. Right click on the environment of Downloads and select “Open in Terminal”.
5) Write the following commands mentioned on the above website in Terminal and press Enter.
chmod +x ./QGroundControl.AppImage
6) Now, you have QGroundControl installed on your computer. You can open it by double clicking on file  QgroundControl.AppImage in Downloads.
(Section 5.1 is inferred from 2:40 to 4:15 of the clip on: https://www.youtube.com/watch?v=-zEddRFbMvQ)