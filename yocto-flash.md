* Flashing a pre-built Yocto image to an SD card

** Prerequisites

   - Blank microSD card, > 2 GiB

   - Bash terminal/Linux environment on your computer

** Steps

   Note: this is partially adapted from the [[https://www.raspberrypi.org/documentation/installation/installing-images/linux.md][Raspberry Pi installation guide]].
   If you're in Windows you can try one of [[https://www.raspberrypi.org/documentation/installation/installing-images/windows.md][these programs]], just make sure to unzip the compressed image first.

   Download [[https://drive.google.com/file/d/1Kz3a7ylPrvh3pxZz5EkwARKeRLj5R6fp/view?usp=sharing][my compressed SD image]]; other recent Ocra images (e.g. from Thomas Witzel/Danny Park) should also work.

*** Windows method
Note: this is partially adapted from the [[https://redpitaya.readthedocs.io/en/latest/quickStart/SDcard/SDcard.html#windows][ Download and install SD card image (Windows)]].
Using, for example, the program [[https://win32-disk-imager.uptodown.com/windows][Win32 Disk Imager]], one should follow these steps below:
1.  Unzip the compressed image.
2.  Insert SD card into your PC or SD card reader.
3.  Download [[https://win32-disk-imager.uptodown.com/windows][Win32 Disk Imager]] and install it.
4.  Right-click on the WinDisk32Imager and select Run as Administrator.
5. Under image file box select unzipped Red Pitaya image file, File type *.* and select the sdimage-bootpart-202004030120-mmcblk0.direct file (or equivalent).
6.  Under device box select the drive letter of the SD card. !!! Be careful to select the correct drive. If you choose the wrong one you risk erasing data from the computer’s hard disk! You can easily see the drive letter (for example E:) by looking in the left column of Windows Explorer.
7. Click Write and wait for the write to complete.
8. Exit the Imager.

*** Linux method

   Flash it to your SD card, using an SD card reader or similar.
   In the Linux terminal, I navigate to the image location, then use these commands to extract and write the image:
   #+BEGIN_SRC sh
   tar -xvf sdimage-bootpart-202004030120-mmcblk0.direct.tar.bz2
   sudo dd if=./sdimage-bootpart-202004030120-mmcblk0.direct of=/dev/sdd bs=1M && sync
   #+END_SRC
   where =/dev/sdd= is the SD card device; it may be different on your system.
   Immediately after inserting your SD card, you can find out its device using =dmesg | tail= in the terminal.
   *BE SURE OF WHAT YOUR SD CARD DEVICE IS, OTHERWISE YOU COULD LOSE DATA ON YOUR HARD DRIVES - CHECK USING GPARTED OR SIMILAR IF YOU'RE UNSURE.*
   This should take around 3 to 5 minutes.

   You should receive some info similar to:
   #+BEGIN_SRC sh
   1112+1 records in
   1112+1 records out
   1166386176 bytes (1.2 GB, 1.1 GiB) copied, 101.467 s, 11.5 MB/s
   #+END_SRC

   You might want to verify the SD card contents as follows:
   #+BEGIN_SRC sh
   sudo dd bs=1M if=/dev/sdd of=test.img count=1113
   sudo truncate --reference sdimage-bootpart-202004030120-mmcblk0.direct test.img   
   md5sum sdimage-bootpart-202004030120-mmcblk0.direct test.img
   sudo rm test.img
   #+END_SRC
   where =count= is based on what the SD-writing dd command showed (1112+1=1113 in the above example).

   If the MD5 hashes of the two files are identical, all is well; safely eject the SD card if it's mounted (note: some Linux environments will have auto-mounted it).

