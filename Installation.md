Next, we will go through how to install all the software you need for the course. At the bottom you will find videos where we go through the steps on Linux, Mac, and Windows. If you have any problems during the installation of any of the software or want to follow the official guide, we also include them at the bottom.

# Ubuntu 22.04 and 24.04

## Install Multipass

```sh
snap install multipass
```

## Install Webots **R2025a**

```sh
curl -L -O https://github.com/cyberbotics/webots/releases/download/R2025a/webots_2025a_amd64.deb
sudo apt install ./webots_2025a_amd64.deb
```

Do not worry if you see the message:

```
N: Download is performed unsandboxed as root file 
'<SOMETHING>/webots_2025a_amd64.deb' couldn't be 
accessed by user '_apt'. - pkgAcquire::Run
(13: Permission denied)
```

that is expected.

## Install Foxglove

```sh
curl -L -O https://get.foxglove.dev/desktop/latest/foxglove-studio-latest-linux-amd64.deb
sudo apt install ./foxglove-studio-latest-linux-amd64.deb
```

Again, do not worry if you see the message:

```
N: Download is performed unsandboxed as root file
'<SOMETHING>/foxglove-studio-latest-linux-amd64.deb'
couldn't be accessed by user '_apt'. - pkgAcquire::Run
(13: Permission denied)
```

that is expected.

## Setup VM

Follow the instructions on the [Setup Multipass VM](Setup-Multipass-VM) for instructions how to set up the VM.

# macOS

## Install Multipass

1. [Download the Multipass installer](https://canonical.com/multipass/download/macos).
2. Run the downloaded installer and follow the guided procedure.

## Install Webots **R2025a**

```sh
curl -L -O https://github.com/cyberbotics/webots/releases/download/R2025a/webots-R2025a.dmg
open webots-R2025a.dmg
```

## Install Foxglove

1. [Download Foxglove](https://get.foxglove.dev/desktop/latest/foxglove-latest-mac-universal.dmg).
2. Double click to install.

## Setup VM

Follow the instructions on the [Setup Multipass VM](Setup-Multipass-VM) for instructions how to set up the VM.

# Windows 10 and 11

## Windows Terminal

We recommend using the [Windows Terminal that can be installed from the Microsoft Store](https://aka.ms/terminal) for a better experience compared to the Command Prompt or Windows PowerShell.

## Install Multipass

1. [Download the Multipass installer](https://canonical.com/multipass/download/windows).
2. Run the downloaded installer and follow the guided procedure (we recommend you to select `Microsoft Hyper-V` as hypervisor for best performance). It will take some time to enable the Hyper-V hypervisor (if it has not be enabled before) so please be patient.

## Install Webots **R2025a**

Run the commands in a terminal:

```sh
curl.exe -L -O https://github.com/cyberbotics/webots/releases/download/R2025a/webots-R2025a_setup.exe
start webots-R2025a_setup.exe
```

and follow the guided procedure.

## Install Foxglove

1. [Download Foxglove](https://get.foxglove.dev/desktop/latest/foxglove-latest-win.exe).
2. Double click to install.

## Setup VM

Follow the instructions on the [Setup Multipass VM](Setup-Multipass-VM) for instructions how to set up the VM.

# Official Instructions

[Installation instructions for Multipass](https://documentation.ubuntu.com/multipass/en/latest/how-to-guides/install-multipass/).

[Installation instructions for Webots](https://cyberbotics.com/doc/guide/installing-webots).

[Installation instructions for Foxglove](https://foxglove.dev/download).

## Setup VM

Follow the instructions on the [Setup Multipass VM](Setup-Multipass-VM) for instructions how to set up the VM.