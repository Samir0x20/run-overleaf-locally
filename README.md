# Objective
This repository explains how to run Overleaf locally on Windows 11 using WSL.

# Guide

## Step 1.

Run this command on *PowerShell* to verify if **WSL** is installed:
```cmd
wsl --version
```
If it's not installed, run this command:
```cmd
wsl --install
```
(run PowerShell as Administrator)

## Step 2.

Create a light version VM of Ubuntu and set it to WSL version 2 with:
```cmd
rem you can choose whatever name, but remember to change it for the other commands
wsl --install -d Ubuntu --name overleaf 
wsl --set-version overleaf 2
```
If you encounter an issue with virtualization, check if your CPU and [Windows](https://learn.microsoft.com/en-us/answers/questions/1336873/how-to-solve-wsl-service-createinstance-createvm-h) have virtualization enabled.

## Step 3.

1. Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/). 
2. Then launch Docker Desktop
3. Navigate to *Settings* -> *General* -> select *WSL2*
4. Also navigate to *Settings* -> *Resources* (go up) -> *WSL integration* -> toggle *overleaf* (if not already anabled) -> click on *Apply & restart*

## Step 4.

On PowerShell or Command Prompt, run the following commands: 
```cmd
wsl -d overleaf
cd /home/overleaf
git clone https://github.com/overleaf/toolkit.git
cd toolkit
./bin/init
```

Set SIBLING_CONTAINERS_ENABLED to false. You can also change the port number if you wish to:
```cmd
nano config/overleaf.rc
```
Press **CTRL+X** to save the file, and **CTRL+X** to exit.

## Step 5.

Start the containers:
```sh
./bin/up
```
NOTE: If Docker is unavailable, then restart Docker Desktop after repeating Step 3.

In a browser, open [http://localhost/launchpad](http://localhost/launchpad) to create an admin. Then navigate to [http://localhost/login](http://localhost/login).

NOTE: Remember to add your port in the URL if it's not 80 by default.

## Step 6.
Once overleaf is running properly, we have to install all the import packages (e.g. \usepackage(graphicx)). Inside your light version vm, run those 2 commands:

NOTE: *scheme-full* means it'll install all the latex packages and takes around 4GB to 5GB.
```sh
sudo docker exec -it sharelatex bash
tlmgr install scheme-full
```

























