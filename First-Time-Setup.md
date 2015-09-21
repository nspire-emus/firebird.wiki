Firebird requires you to have the dump files from a soft-modded Ti-Nspire. You will need boot1 and boot2, as well as a compatible operating system image. You will then use firebird to assemble a flash image, and emulate the calculator.

### Getting the Operating System

Download the proper operating system below for your calculator. 3.9 is the recommended operating system. [If you are on OS X, do not use 3.6](https://github.com/nspire-emus/firebird/issues/16)

 Version | CX | CX CAS
 --------|----|--------
 4.0     | [Texas Instruments](https://education.ti.com/en/us/software/details/en/E7EE7A44207B41069B05C45A8149A7F9/ti-nspirecx_os) | [Texas Instruments](https://education.ti.com/en/us/software/details/en/0607F21D07B14ACB9EE85E57A9C30EDA/ti-nspirecxcas_os)
 3.9     | [TI-Planet](https://tiplanet.org/forum/archives_voir.php?id=130763) | [TI-Planet](https://tiplanet.org/forum/archives_voir.php?id=83088)
 3.6     | [TI-Planet](https://tiplanet.org/forum/archives_voir.php?id=29556) | [TI-Planet](https://tiplanet.org/forum/archives_voir.php?id=29554)

Please note: **UPGRADING YOUR CALCULATORS OS IS IRREVERSIBLE. NDLESS IS NOT COMPATIBLE WITH OS 4.0**

### Installing Ndless

There are many good tutorials for installing Ndless, so I will simply point you to the website: [ndless.me](http://ndless.me/)

### Dumping boot1 and boot2

First of all, you need to download [Polydumper](https://tiplanet.org/forum/archives_voir.php?id=3829) from the TI-Planet forums. If your calculator is running OS 3.6, as of the publication of the guide you will use the standard polydumper.tns. If you have an older OS, please refer to the table below:

 File                       | OS                                      | Nspire               | Ndless
----------------------------|-----------------------------------------|----------------------|---------------
polydumper_1.1.9170_CAS.tns | 1.1.9170                                | CAS                  | 1.0/1.1/1.1.1
polydumper_1.1.9227.tns     | 1.1.9227                                | non-CAS prototype    | 1.1 prototype
polydumper_1.1.9253.tns     | 1.1.9253                                | non-CAS              | 1.0/1.1/1.1.1
polydumper_1.2.2344_CAS.tns | 1.2.2344                                | CAS prototype        |1.2 prototype
polydumper_1.2.2394_CAS.tns | 1.2.2394                                | CAS                  | 1.2
polydumper_1.2.2398.tns     | 1.2.2398                                | non-CAS              | 1.2
polydumper_1.7.tns          | 1.7.2733, 1.7.2741                      | CAS, non-CAS         | 1.7
polydumper_2.0.tns          | 1.7.2733, 1.7.2741, 2.0.1.60, 2.1.0.631 | CAS, non-CAS         | 2.0
polydumper_3.1.tns          | 3.1.0.392                               | CAS, non-CAS, CX, CM | 3.1
polydumper_4.0.tns          | 3.1.0.392, 3.6.0.546, 3.6.0.550         | CAS, non-CAS, CX, CM | 3.1/3.6

Upload the proper polydumper file to your nspire, ensure Ndless is running, and launch the file. It will automatically dump the files, and save them to the root of the calculator. Download these files back to your computer, and if you wish, remove the .tns extention.

### Assembling Flash Image

Launch firebird, and click 'Flash' in the top left hand corner, and select 'Create Flash'. Select the kind of calculator you have, (Most likely CX or CX CAS), and the boot2.img, manuf.img, diags.img, and the operating system file you downloaded earlier. Save this to a location where it will not get moved, (Such as your documents folder), and save it as nspire.img. Now, move boot1 into the same location. 

In your firebird window, click Settings, and then Nspire. Underneath Boot1, click Select file, and navigate to the location you moved the file to. Select boot1.img, and click open. Do the same for nspire.img, or whatever you named the flash file you created earlier. Now that those two files are loaded, click Emulation in the top left hand corner, and click Restart. If you followed all the above steps correctly, it should be working!