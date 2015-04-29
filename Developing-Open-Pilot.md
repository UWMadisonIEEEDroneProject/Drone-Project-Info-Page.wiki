To ease in getting started with the development of Open Pilot, we have setup a virtual machine with 64-bit Ubuntu 14.10 that is available here.  The goal behind setting this VM up was to have a standard development environment, and to ease in developing the Open Pilot software without having to set up the build environment.

# Getting Started #

You will need a machine with at least 30 GB of free space.  It is probably best if you have administrative privileges.

1. Download the virtual machine.  Start this first because it is a large download.

2. Download Virtual Box.  This is the virtualization software that the virtual machine was set up with.  The VM might work with VMWare too, if that is the only virtualization software available.  Virtual Box was preferred because it includes the ability to take snapshots of the VM, which is not an option with the free version of VMWare.  Choose the version of Virtual Box appropriate for your OS; make sure to select a 64-bit version if installing on a Linux host.

3. Install Virtual Box.

4. After the virtual machine finishes downloading, upzip the download.

# Setup the VM #

1. Launch Virtual Box

2. Select `File -> Import Appliance`

3. Using the file browser, navigate to the folder you unzipped the virtual machine to and select `IEEE Drone Open Pilot Build.ovf`

4. Click `Next`

5. Adjust the CPU and RAM settings as necessary for the physical machine you are working with.  I usually set the CPU value equal to the number of physical cores my host machine has and the RAM value equal to about half of the physical memory available on the host.

6. Click `Import`

# Starting the VM #




