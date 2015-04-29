## Open Pilot Development VM ##

To ease in getting started with the development of Open Pilot, we have setup a virtual machine with 64-bit Ubuntu 14.10 that is available here.  The goal behind setting this VM up was to have a standard development environment, and to ease in developing the Open Pilot software without having to set up the build environment.

This VM is setup with the 64-bit version of Ubuntu 14.10.  It has the default Unity desktop environment installed, as well as the Cinnamon desktop environment, which is set as the default when booting the included account.  Our fork of the Open Pilot project, available here, has been cloned and built on this machine.  The VM has a snapshot of the state the machine was in when it was uploaded; this snapshot is `Deploy`.  Additionally, the account on this VM has some useful aliases specified in `.bashrc` and (in my opinion) improved tab behavior in `.inputrc`.

## Getting Started ##

You will need a machine with at least 30 GB of free space.  It is probably best if you have administrative privileges.

1. Download the [virtual machine](https://drive.google.com/open?id=0B42DL69ZZixQclpnTWxULS1zam8&authuser=0).  Start this first because it is a large download.

2. Download [Virtual Box](https://www.virtualbox.org/wiki/Downloads).  This is the virtualization software that the virtual machine was set up with.  The VM might work with VMWare too, if that is the only virtualization software available.  Virtual Box was preferred because it includes the ability to take snapshots of the VM, which is not an option with the free version of VMWare.  Choose the version of Virtual Box appropriate for your OS; make sure to select a 64-bit version if installing on a Linux host.

3. Install Virtual Box.

4. After the virtual machine finishes downloading, upzip the download.

## Setup the VM ##

1. Launch Virtual Box.

2. Select `File -> Import Appliance`.

3. Using the file browser, navigate to the folder you unzipped the virtual machine to and select `IEEE Drone Open Pilot Build.ovf`.

4. Click `Next`.

5. Adjust the CPU and RAM settings as necessary for the physical machine you are working with.  I usually set the CPU value equal to the number of physical cores my host machine has and the RAM value equal to about half of the physical memory available on the host.

6. Click `Import`.

## Starting the VM ##

1. You should now see a new VMin the column along the left of the Virual Box window.

2. Select the new VM and click `Start` at the top of the Virtual Box interface.

3. You should now see a new menu going through some boot information.  Once the VM loads the GNU GRUB menu, click into this window, use the arrow keys to select `Ubuntu` and press `Enter`.

4. After a bit, you will be presented with the Ubuntu login screen.  You should see an account with my name (Jakob Olandt).  Enter the IEEE UW Madison password (ask someone for this password if you don't know it).

5. You should now have loaded onto the Ubuntu desktop.

## First Time Use ##

1. The first step is to run `gitConfigScript` from a terminal window.  This will set up you git profile on the machine.  If you plan on sharing this VM, run this script whenever you login.

2. Now you can navigate to the directory where our fork of the Open Pilot project has been checked out.  `cd ~/IEEE_Drone/OpenPilot`.

3. If you wish, you can start Eclipse from the start menu, which should open the project by default.  Currently, Eclipse has not been set up to build the project; building should be accomplished with `make` from the command line.

4. The command `gcs` has been aliased in the `.bashrc` for this account to run OpenPilot GCS from the project build directory.

5. Use the VM however you would use any install of Linux.

## Important External Documentation ##

* [Open Pilot Developer Wiki Main page](https://wiki.openpilot.org/display/WIKI/OpenPilot+Developer+Manual)

* [OP Wiki Make Instructions](https://wiki.openpilot.org/display/WIKI/Make+Basics)
