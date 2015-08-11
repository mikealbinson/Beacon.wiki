Welcome to the Beacon wiki!

Here's a quick walkthrough of what you will need to do to get the beacon up and running relatively (hopefully) painlessly. 

##First thing's first
Plug it in. Depending on what you need to do, just running everything through the serial port may be easiest, although showing this things autonomy is one of it's cooler features. 

You can follow [this guide](https://software.intel.com/en-us/get-started-edison-osx-step3) for a very good guide to get yourself set up over the serial port. Then, if you want to work over SSH you can connect to your wifi network using: `configure_edison --wifi` on the Edison's command line (**MAKE SURE IT IS THE SAME NETWORK THAT YOUR COMPUTER IS CONNECTED TO**) and then you can SSH into the Edison by using the command: `ssh root@ticketfly_edison.local` on your computer's command line. That should allow you to communicate with the Edison's command line without the serial port