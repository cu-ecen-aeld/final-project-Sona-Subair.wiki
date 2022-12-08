# Overview
This page provides an overview of Sona's contribution to the AESD Final Project

# Video Outline
Todo : https://drive.google.com/file/d/1-xEqkTmPZGAIluC-L1cRvGbqpjylmW3N/view?usp=share_link

The video demonstrates:
* Setup the buildroot configuration to enable communication with UART and I2C.
* Establish successful socket communication between server and client beaglebone to display values to user.
* Setting up Lan communication.

# Challenges
My most difficult challenge when implementing this project were:
* The latest buildroot version and Ubuntu 22.0 was not yielding consistent working image with UART and i2c patches, we had to migrate to buildroot 2019.
* Figuring out testing the communication between server and client using single beaglebone.
* Figuring out the client side communication.

# Lessons Learned
The most important topics I learned from this project were:
* Refer to already known successful work at first to get a through overview.
* Overlay network interfaces, Lan Setup, Device tree and buildroot setup.
