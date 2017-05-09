<h1>Installation</h1>

The DGL site is built upon MeteorJS, which handles most of the installation for you. It will install NodeJS (the engine), MongoDB (the database), React (the user interface), and various other utilities to allow client/server communication. 

However, Meteor operates in a Linux environment, which means you'll first be installing a Virtual Machine (VM) running Ubuntu (a flavour of linux). The VM will allow you to run Linux within your Windows operating system, without actually installing the operating system. This is achieved by creating a small, standalone environment within your computer's memory, so anything you do within the VM won't affect your computer at all. In fact, you can create or destroy anything within the VM without even touching your computer's files; it's all virtual. 

<h3>The Virtual Machine (VM)</h3>

Installing the Virtual Machine will be easy to do, as most of the server options have been preconfigured for you; the only thing you'll need to do is download the appropriate software and run the commands given below. 

VirtualBox is the most popular virtual machine software, but it's not designed for sharing those VMs with other people. Vagrant is a popular utility for distributing micro-environments amongst developers, as it will create the same environment for everyone, so we'll all be on the same page. We won't have to worry about your current system configuration, file architecture, or any conflicting software. We will simply run Vagrant, which will download Ubuntu and create a Virtual Machine through VirtualBox, wherein you'll run the web server.

Once created, the virtual machine will act just like a regular server on a remote computer, even though it's within your computer's memory. Therefore, you'll access the web server like it's a remote server, using FTP and SSH. This will be ideal, as it will give you practice using remote commands for when the server is actually hosted elsewhere.

<h3>Installation of VirtualBox</h3>

VirtualBox should be downloaded from here: https://www.virtualbox.org/wiki/Downloads

Download the appropriate installer for your operating system. Proceed through the installation, but you don't need to ever launch this software, Vagrant will do that for you.

<h3>Installation of Vagrant</h3>

Vagrant should be downloaded from here: https://www.vagrantup.com/downloads.html

Download the appropriate installer for your operating system. Proceed through the installation.

<h3>Download Vagrantfiles</h3>

The two configuration files for the server are found here: https://drive.google.com/open?id=0BwA7OzISoJVuaUFwXy1CeEtmYVk

Create a new folder within your Vagrant installation folder, which will house your project files. Download both files above and place them in the new project folder you created. 

<h3>Initialize Vagrant</h3>

Open a command prompt in Windows -- this can be done by searching for "Command" in Windows search bar, or by running cmd.exe from the run dialog. Make sure to run this as administrator, lest you run into problems with permissions.

Navigate to your Vagrant project folder using DOS commands. e.g.: 

**cd C:/vagrant/myproject/**

Test to see that Vagrant is installed correctly by typing: 

**vagrant --version**

which should respond with a version number like "Vagrant 1.9.4".

Enter the command: "**vagrant up**" to launch your VM. This will go through a download/setup process and automatically configure the linux virtual machine. It will take a few minutes, and it must download roughly a gigabyte of data.

Enter the command: "**vagrant ssh**" to connect to your new VM via SSH.

<h3>Download project from GIT</h3>

We want to clone our DGL project from github, and switch ourselves to the "Develop" branch. We don't want to write to the "Master" branch until we're confident about our releases, that way we don't overwrite each other and introduce bugs. The Master branch is only committed when stable milestones are reached in development.

Enter the following commands, in order (replace your name and email):

**git config --global user.name "Your Name"**

**git config --global user.email "you@example.com"**

**git clone https://github.com/DigitalGamingLeague/DGL.git dgl**

This will create a folder named "dgl", which will be our working directory. Let's navigate to that directory now:

**cd dgl**

Let's change to the Git Branch that we want to work on, which is "develop".

**git checkout develop**

<h3>Initialize Meteor</h3>

Almost there! We just need to launch Meteor, and allow it to go through it's one-time setup on your VM.

Type the following into your command prompt, in order, while still connected to your VM via SSH (each command will take a while to complete, and some may give some errors, but hopefully nothing fatal):

**meteor update**

**meteor npm update**

**meteor**

Your web server should now be running on port 3000. Try opening your browser and navigating to: 127.0.0.1:3000
