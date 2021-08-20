# The RaspberryPi 4
The processor is an armv7.  Keep this in mind as prior Raspberry Pi models have different processors, e.g. armv6.

# Additional Software
Keep in mind that the software made available through the convenience of the `apt install` facility is often older and may not be suitable for our needs.  You cannot assume that because it is offered in the Raspberry apt cache that it is current.

## Git
Git is not in the standard image of a Raspberry Pi (the default basic image).  Using the version of git offered through apt is fine.

    sudo apt install git

## Rust Compiler
Definitely a custom install.  The Rust project makes it easy to install.

## Nodes.js
This is trickey.  Given the various processors for the various models of Rapsberry Pi, you have to determine first what is the processor your Raspberry Pi has.  For example, earlier models have the armv6 processor which the Node project has decided to no longer support "in production" starting with v. 12.0.0.  The Raspberry Pi4 has an armv7 processor, so you have a suitable platform to install the current high watermark of Node.js which as of 8/2021s is v. 14.

## npm

