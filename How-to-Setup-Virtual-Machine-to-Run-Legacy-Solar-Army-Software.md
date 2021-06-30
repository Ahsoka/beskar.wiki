### Installing VirtualBox and Setting up Virtual Environment
1. First you will need to install VirtualBox, which you can install from [here](https://download.virtualbox.org/virtualbox/6.1.22/VirtualBox-6.1.22-144080-Win.exe) (for Windows, VirtualBox version 6.1.22).

2. Run the setup exe.  The default configuration options do not need to be changed.

3. Next you will need to install the Windows 7 ISO, which can be installed from [here](https://download.microsoft.com/download/1/E/6/1E6B4803-DD2A-49DF-8468-69C0E6E36218/7601.24214.180801-1700.win7sp1_ldr_escrow_CLIENT_ULTIMATE_x86FRE_en-us.iso) (Windows 7 32-bit Ultimate Edition Service Pack 1).

4. After installing the Windows 7 ISO, follow the instructions in [this video](https://www.youtube.com/watch?v=cpRTGtCmZUs).  This guide will pick up after the last instruction in the video.

### Configuring Virtual Environment and Transferring Essential Files
5. After setting up the virtual environment, you will need to install the `SolarMaterialsDiscovery` software, which you can install from [here](https://github.com/Ahsoka/beskar/files/5646121/SolarMaterialsDiscovery.zip).

6. Once you install the `SolarMaterialsDiscovery` software you will need to extract the `.zip` file in order to access the software.  The extracted file should be a single `.exe` file titled `SolarMaterialsDiscovery`.

7. After extracting the software file you will need to transfer it to the virtual machine.  In order to facilitate the transfer you will need to enable **Drag and Drop** in the virtual machine. You can enable it by clicking **Host to Guest**.  If you want to transfer files from the virtual machine to your computer click **Bidirectional**. See the image below. ![Enable Drag and Drop in Virtual Machine](https://user-images.githubusercontent.com/34612646/101227579-338a1080-364d-11eb-9f1c-4ae40b1aa510.png)

8. After enabling **Drag and Drop**, you can transfer file to the virtual machine by simply dragging the file from File Explorer into the virtual machine.

**⚠ Alert!** You must have all your windows **minimized in the virtual machine** in order for **Drag and Drop** to work.  Also you cannot drag a file to a folder on your desktop, you can only transfer it to the desktop.  Once the file is on your desktop you then can transfer it to other locations on the virtual machine.

9. Once you have successfully transferred the `SolarMaterialsDiscovery` software to the virtual machine you will need to transfer two more files to the virtual machine. You will need to transfer the `MATLAB Complier Runtime R2012a`, which can be installed from [here](https://ssd.mathworks.com/supportfiles/MCR_Runtime/R2012a/MCR_R2012a_win32_installer.exe), and the `National Instruments Drivers for MATLAB R2012a`, which can be installed from [here](https://download.ni.com/support/softlib/multifunction_daq/nidaqmx/9.5/NIDAQ950f2.zip).

10. After you have transferred the `MATLAB Complier Runtime R2012a` and the `National Instruments Drivers for MATLAB R2012a` to the virtual machine, you need to install the MATLAB Complier Runtime R2012a (on the virtual machine).  You can do this by simply double clicking the `.exe` file and clicking through the setup window.  The default configurations do not need to be altered.

11. After you have successfully installed the `MATLAB Complier Runtime R2012a`, you can now install the `National Instruments Drivers for MATLAB R2012a` (on the virtual machine).  Before you do this you must first extract the `.zip` file, if you haven't already done so.  After extracting the `.zip` file you be presented with folder called `NIDAQ950f2`.  Open this folder and double-click `setup.exe`.  See the image below for reference.  The default configurations do not need to be altered. ![setup.exe in NIDAQ950f2 folder](https://user-images.githubusercontent.com/34612646/101228699-af865780-3651-11eb-8de1-b8b40eba0e68.jpg)

### Test the Solar Army Software `SolarMaterialsDiscovery`

12. After installing the `National Instruments Drivers for MATLAB R2012a`, you can now test the `SolarMaterialsDiscovery` software!  In order to test the software you can simply double click the `SolarMaterialsDiscovery.exe` file. You should be presented with the error below if all the previous software has installed correctly.

**Correct Error Message**

![Correct Error Message if Software Installed Properly](https://user-images.githubusercontent.com/34612646/101229255-31778000-3654-11eb-8fdd-add7e064a6f1.png)


***


If you get this error message, it means the `MATLAB Complier Runtime R2012a` did not install properly, try installing it again.

![MATLAB Complier Runtime R2012a didn't install correctly](https://user-images.githubusercontent.com/34612646/101229336-916e2680-3654-11eb-8aee-a1c3d5f306c1.png)

If you get this error message, it means the `National Instruments Drivers for MATLAB R2012a` did not install properly, try installing it again.

![National Instruments Drivers for MATLAB R2012a did not install properly](https://user-images.githubusercontent.com/34612646/101229424-08a3ba80-3655-11eb-9a3c-66edf58fba99.png)

***
### Use the SEAL Kit! 🧪
13. Now, connect the SEAL kit to your computer and then power it on.  Make sure you have the SEAL kit assembled before connecting it to your computer.

14. After connecting the SEAL kit to your computer click on **National Instruments USB DAQ**.  After the SEAL Kit successfully connects to the virtual machine their should be a checkmark next to the **National Instruments USB DAQ**.  See image below for reference. ![National Instruments USB DAQ Checkmark](https://user-images.githubusercontent.com/34612646/101229873-37229500-3657-11eb-9eb3-df7abaac50b8.png)

15. Now run the `SolarMaterialsDiscovery` software.  Everything should now work!  If you run into any errors try running the `SolarMaterialsDiscoverySoftware` as administrator.  In order to run a program as administrator **right click** the program you want to run, in this case that would be the `SolarMaterialsDiscovery` software, and click **Run as administrator** from the options.