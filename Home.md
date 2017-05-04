<h1>Installation</h1>

The DGL site is built upon MeteorJS, which handles most of the installation for you. It will install NodeJS (the engine), MongoDB (the database), React (the user interface), and various other utilities to allow client/server communication. 

However, Meteor operates in a Linux environment, which means you'll first be installing a Virtual Machine (VM) running Ubuntu (a flavour of linux). The VM will allow you to run Linux within your Windows operating system, without actually installing the operating system. This is achieved by creating a small, standalone environment within your computer's memory, so anything you do within the VM won't affect your computer at all. In fact, you can create or destroy anything within the VM without even touching your computer's files; it's all virtual. 

<h3>The Virtual Machine (VM)</h3>

Installing the Virtual Machine will be easy to do, as most of the server options have been preconfigured for you; the only thing you'll need to do is download the appropriate software and run the commands given below. 

Vagrant is a popular utility for distributing micro-environments amongst developers, as it will create the same environment for everyone, so we'll all be on the same page. We won't have to worry about your current system configuration, file architecture, or any conflicting software. We will simply run Vagrant, which will download Ubuntu and create a Virtual Machine in which you'll run the web server.

Once created, the virtual machine will act just like a regular server on a remote computer, even though it's within your computer's memory. Therefore, you'll access the web server like it's a remote server, using FTP and SSH. This will be ideal, as it will give you practice using remote commands for when the server is actually hosted elsewhere.

<h3>Installation of Vagrant</h3>

Vagrant should be downloaded from here: https://www.vagrantup.com/downloads.html

Download the installer for the operating system that you're currently running (Windows). Proceed through the installation steps.