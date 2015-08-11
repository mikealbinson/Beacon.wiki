Welcome to the Beacon wiki!

Here's a quick walkthrough of what you will need to do to get the beacon up and running relatively (hopefully) painlessly. 

##First thing's first
Plug it in. Depending on what you need to do, just running everything through the serial port may be easiest, although showing this things autonomy is one of it's cooler features. 

You can follow [this guide](https://software.intel.com/en-us/get-started-edison-osx-step3) for very good instructions on how to get yourself set up over the serial port. Then, if you want to work over SSH (just to show off) you can connect to your wifi network using: `configure_edison --wifi` on the Edison's command line (**MAKE SURE IT IS THE SAME NETWORK THAT YOUR COMPUTER IS CONNECTED TO**) and then you can SSH into the Edison by using the command: `ssh root@ticketfly_edison.local` on your computer's command line. That should allow you to communicate with the Edison's command line without the serial port. 

#### Aside: Getting the files on the Edison
[This guide](https://learn.sparkfun.com/tutorials/edison-getting-started-guide#ssh-ing-into-the-edison) is also helpful if you would like to transfer files with the Edison. To stay consistent with the rest of the walkthrough, put the Beacon folder in the root directory.

##Getting the beacon service going
Thankfully this is the relatively easy part. Assuming you've got your command line up (and that this is the first thing you're doing) enter: `cd Beacon` If that doesn't work use the absolute path: `cd /home/root/Beacon`. From here enter `node BeaconMachineManager.js`  You should now be up and running!

##Things to note:
* The Edison Ultrasonic calibrates on boot up, so it is advisable not to move it once it starts up
* The bluetooth is still in need of some work to get rid of corner cases
* See the indicators directory for an explanation of why the buzzer sometimes goes on the fritz