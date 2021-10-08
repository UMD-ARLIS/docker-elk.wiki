Welcome to the docker-elk wiki!

## Instructions for installation of Docker Desktop on Alienware boxes - Docker Desktop

Update to latest Windows Home 10
Download Docker Desktop
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

NOTE: Not sure if the dism instruction should go before or after the update
but restart is probably required if performed alone.

References URLs for the rest of the install:
https://docs.microsoft.com/en-us/windows/wsl/install
_NOTE: I can't get the >wsl --install to actually work_
_not sure why it's listed._

https://docs.microsoft.com/en-us/windows/wsl/install-manual

## Actual Steps Here:

### Step 1 - Enable the Windows Subsystem for Linux
    dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

### Step 2 - Check requirements for running WSL 2
  *  essentially run the Windows 10 update 

### Step 3 - Enable Virtual Machine feature
  *  dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
  *  restart and update to WSL 2

### Step 4 - Download the Linux kernel update package
  *  run the MSI from here:
  *  https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi

### Step 5 - Set WSL 2 as your default version
  *  wsl --set-default-version 2

### Step 6 - Install your Linux distribution of choice
*  Select the link for Ubuntu 18.04 LTS it will open the Microsoft Store
*  Install it - but wait to launch
 *  https://www.microsoft.com/store/apps/9N9TNGVNDL3Q

## Docker Desktop Installation
*  Download from https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe
*  For WSL2 (for Windows Home) ensure that WSL2 option is selected on configuration page
*  Launch the installer and sign out when indicated
*  Accept the license agreement

Set vm.max_map_count to an appropriate value
   *  From powershell admin

    wsl -d docker-desktop

    echo -e "\nvm.max_map_count = 262144\n" >> /etc/sysctl.d/00-alpine.conf

    exit

* restart Docker Desktop


