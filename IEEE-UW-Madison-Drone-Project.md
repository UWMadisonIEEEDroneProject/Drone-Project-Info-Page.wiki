
# Overview
We are working to develop drones that serve practical uses to society. Our current mission is to mount antennas to a drone in order to locate a RF-emitting radio location collar. We are working with the Civil Air Patrol and Project Lifesaver in Florida to resolve the problem of locating people who find themselves lost easily (people with dementia, Alzheimers,my dog, etc...). There are lots of practical uses for creating this type of technology and we're still only in our beginning stages. 

In addition to drone related applications, the location finding software can be applied in different scientific fields to provide a cheap, automated alternative to current radio location techniques. Collaborations with multiple different departments at the University of Wisconsin-Madison are being considered.

# Research Projects
## UAV frame/flight dynamics design and testing
We need to design a specific frame to carry/integrate the RDF antennas, camera attachment with gimble, and on-board processors. The frame could be a quad, or more.  Fixed aircraft are also an option for longer distance flights.

##  Flight planning
Using the GPS, and direction data from our antennas we intend to plot the flight path. This can use one of our existing quads equipped with a new GPS unit. 

## Co-processor 
Included on the drone will be a processor dedicated to interpreting the samples collected from our antenna array,  and interfacing with the flight controller. The computer will most likely be a Raspberry Pi, BeagleBone Black, or an Odroid product (Odroid W). This section requires both software and hardware systems designers.

## Antenna Design
Interested in designing, fabricating, and testing antennas that can fly and be RDF antennas.

## DSP 
Work on RF pulse detection algorithms to discover which direction the pulse is coming from.  Use the DTV-B dongles and figure out how to port it to the flight processor.

## Ground Apps
Modify the OpenPilot Ground Control Station to show the RDF output and create a heat map to show areas that the radio locator collar may be located. This will require heavy graphical software development.  A virtual machine has been set up to create a standard environment for developing OpenPilot.  A guide to using the VM is available [here](https://github.com/UWMadisonIEEEDroneProject/Drone-Project-Info-Page/wiki/Developing-Open-Pilot).