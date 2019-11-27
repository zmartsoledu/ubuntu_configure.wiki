# Pre-Configured Ubuntu installation
The software and guidance provided here comes under no warranty. We are not responsible for any damage of any kind. Otherwise, please feel free to use, modify and redistribute in accordance with the [MIT license](https://github.com/zmartsoledu/ubuntu_configure/blob/master/LICENSE) terms. The steps are not designed for dual/multi boot. Please feel free to get in touch for any questions/feedback via zmartsol@gmail.com. Please prefix the subject of any email with **[ubuntu_configure]**.

## Option a: Using a pre-generated iso image
You can download the desired image from [this link](https://drive.google.com/drive/folders/1mwj2Gd7tYOyJ_GqXYH35g-CVoMl_UJV8)
## Option b: Creating the modified iso image by yourself
If you do not want to use a pre-generated image, you can follow the steps below to create the image yourself. Especially, if you have security concerns, you can check what the **iso_modifier.sh** does and the contents of the preseeding files copied across. 
* Download the Ubuntu **server** image of your choice, ie [ubuntu-18.04.2-server-amd64.iso](http://old-releases.ubuntu.com/releases/18.04.2/ubuntu-18.04.2-server-amd64.iso)
* Clone this repo by ```git clone git@github.com:zmartsoledu/ubuntu_configure.git``` or ```git clone https://github.com/zmartsoledu/ubuntu_configure.git```
* If you are going to burn the generated image to a pendrive, insert a spare one and get the device name by ```lsblk -do name,tran | grep "usb" | grep -E "^sd" | cut -d" " -f1```. If you are going to use the iso on a virtual machine, you can skip this step.
* Then, ```cd ubuntu_configure/pre_install```
* Create the image by ```sudo ./iso_modifier.sh --iso ~/Downloads/ubuntu-18.04.2-server-amd64.iso --usb /dev/sdc```. The path after **--iso** depends on where you store the original iso image. **--usb** is optional as explained above.
* If you want to test the image by using qemu, read the instructions printed at the end of image generation, including how to install qemu and start it with the image. The iso file is kept under ```/tmp/ubuntu-18.04.2-modified.iso```
# Creating a bootable usb medium (not required for virtual machine installations)
You are a bit on your own at this step as there are various different tools on different operating systems to create bootable installation usb mediums. However, you can find some examples below. Also, please be careful which device you program the iso on as picking the wrong medium would trash the contents of the target.

Obviously, when following the tutorials, you should burn the iso image that you downloaded at **Option a** or generated at **Option b**, not referenced official/vanilla iso images.

[Windows](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-windows#0)

[Windows (Option 2)](https://itsfoss.com/bootable-windows-usb-linux/)

[Ubuntu](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-ubuntu#0)

[Linux CLI](https://vitux.com/how-to-create-a-bootable-usb-stick-from-the-ubuntu-terminal/)

[Mac](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-macos#0)

# Continuing with the installation
Once you boot with the modified iso, you are presented with 4 extra options at the top
### unencrypted unattented
### unencrypted semi-unattented
### encrypted unattented
### encrypted semi-unattented

If you are using a system with a graphics device attached, you can skip this paragraph. However, if you have a serial output only, you should see the grub menu on the serial terminal as well. So, highlight the option you want to continue with, press _e_ or _F6_ depending on the active grub type, add _console=ttyS0,9600_ before the _file=_ text where _ttyS0_ is the serial device name and might be different on your system, so is the baud rate, then hit _CTRL-X_ or _enter_ to boot with the serial io.

The difference between **encrypted** vs **unencrypted** options is if the installation is going to encrypt the installation medium or not.

The difference between the **unattended** vs **semi-unattended** options is, if the installation is going to use default username, password, encryption passphrase and hostname or you are going to be prompted for these values. In either way, rest of the options are selected automatically.

If you pick **unattended**, the **encryption passphrase** is ```ubuntu```, the **username** is ```ubuntu```, **password** is ```ubuntu``` and the **hostname** is ```preseeded```. The installation comes with ssh-server enabled and knowing the hostname might come handy if you want to ssh in after the first boot. Don't worry, you can disable the ssh-server during the **post-installation** steps.

# Post installation
When the installation completes, remove the installation source medium, ie the pendrive or the mounted iso image on the virtual machine, then, restart the system.

Once you log in, either physically or via ssh;
1. ```cd /home && ./postinstall.sh```
2. ```cd ~/ubuntu_configure/post_install```
3. The post installation scripts are conveniently prefixed with numerals and they all need to be executed as ```sudo```. If you picked an _unattended_ installation option, you might want to start with ```sudo ./1_a_user_psswd_mods.sh``` to change the encryption passphrase, default sudo user and its password. If you do so, upon completion,

    Restart the PC

    cd ~/ && sudo ./first_boot.sh

    Repeat step 1

    Come back here and jump to next step

4. ```cd ~/ubuntu_configure/post_install && sudo ./1_b_upgrade_after_first_boot.sh``` This step's main job is performing an `apt-get update && apt-get upgrade` after first boot and then reboot
5. ```cd ~/ubuntu_configure/post_install && sudo ./1_c_server_extras.sh``` At the end of this step, you'll have your system configured as a headless server. If you do not need a desktop environment, you can stop here. Otherwise, proceed to the next step.
6. ```cd ~/ubuntu_configure/post_install && sudo ./2_pre_graph.sh && sudo reboot``` This step installs the graphics card driver and the basic desktop environment.
7. ```cd ~/ubuntu_configure/post_install && sudo ./3_post_graph.sh.sh && sudo reboot``` Installs some commonly used desktop tools. When _3_post_graph.sh_ completes, it prompts you for the optional extras. If you say 'Y', then it executes _4_graph_optionals.sh_ automatically.
8. ```cd ~/ubuntu_configure/post_install && ./run_manually.sh```

Now you should have completed all the installation and configuration steps. Enjoy your newly setup system and please report and issues encountered to zmartsol@gmail.com with the **[ubuntu_configure]** prefix in the subject. 
You should have an ```install.log``` file in the ```post_install``` folder which holds the installation logs. It might be handy to debug any issues and I'd appreciate if you could attach it to your emails, where available.