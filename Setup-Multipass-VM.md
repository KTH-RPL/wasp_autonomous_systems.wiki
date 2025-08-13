Now that all the software is installed, we need to create and configure the VM. After this step you should be ready to do the assignments.

# Enabled Multipass Mount Command

We will need to mount a host directory from the VM that will be used for transfering files between the host and the VM. Make sure that the Multipass `mount` command is enabled (on Linux and macOS is should be enabled by default but on Windows it is disabled by default).

```sh
multipass set local.privileged-mounts=Yes
```

# Create VM

We have prepared a [Cloud-init](https://cloud-init.io/) file that will install and setup everything you need inside the VM. To setup the VM you first need to create a shared directory. This directory will be accessable from both the host (your OS) and the guest (the VM). We will use this directory for Webots communication and to share a couple of [Rosbags](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html).

---

**NOTE (optional):** In the VM we have enabled SSH password authentication to make it easier for you to get started. It is not recommended to have password authentication enabled (especially without a root password). If you want to disable SSH password authentication you can change the cloud-init file and set `ssh_pwauth: false` and remove the whole `chpasswd` block. Then after having setup the VM you can add your SSH key (that you need to generate if you have none) by running the command:

```sh
multipass exec wasp -- bash -c "echo `cat <KEY_ON_HOST>.pub` >> ~/.ssh/authorized_keys"
```

---

So fist step, create a directory somewhere on your computer that will be the shared directory. We will refer to this directory (the absolute path to it) as `<SHARED_DIR>`. Second, run the following command to setup the VM and make sure to change the `<SHARED_DIR>` with the absolute path to the directory that you just created:

```sh
multipass launch 24.04 --name wasp --cpus 4 --memory 4G --disk 10G --timeout 1800 --cloud-init https://raw.githubusercontent.com/KTH-RPL/wasp_autonomous_systems/refs/heads/ht25/wasp.yaml -v --mount "<SHARED_DIR>":"/home/ubuntu/shared"
```

This will create a VM using Ubuntu 24.04 as base, with name _wasp_, 4 CPUs, 4 GB of memory, 10 GB of disk, maximum initialization time of 30 minutes (1800 seconds), using the Cloud init [wasp.yaml](https://raw.githubusercontent.com/KTH-RPL/wasp_autonomous_systems/refs/heads/ht25/wasp.yaml) file, with more verbose output (can increase the output by changing `-v` to `-vv`, `-vvv`, and `-vvvv` for more verbose output, or remove for minimum output), and mount the host directory `<SHARED_DIR>` (make sure the directory already exists) to the guest (VM) directory `/home/ubuntu/shared`. You can of course change these values. We recommend at least 10 GB of disk.

It is possible to change number of CPU(s), memory, and disk afterwards as well. As well as add or delete mounts.

## ⚠️ Hyper-V Error on Windows ⚠️

If the above command failed with the output:

```
launch failed: The Hyper-V Windows feature is disabled. Please enable by using the following
command in an Administrator Powershell and reboot:
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

Do as told and then retry above command after the reboot ([see more here from Microsoft's guide on how to enable Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-hyper-v?tabs=powershell&pivots=windows)).

# Verify VM Setup Completed

You can check the state of the VM by running the command:

```sh
multipass info wasp
```

You can check to make sure all ROS packages (last step of the setup) have been built and installed by running the command:

```sh
multipass exec -d ros2_ws/install wasp -- ls
```

if the output is:

```sh
COLCON_IGNORE             local_setup.bash  setup.zsh
_local_setup_util_ps1.py  local_setup.ps1   wasp_autonomous_systems
_local_setup_util_sh.py   local_setup.sh    wasp_autonomous_systems_interfaces
assignment_1              local_setup.zsh   webots_ros2_control
assignment_2              setup.bash        webots_ros2_driver
assignment_3              setup.ps1         webots_ros2_importer
assignment_4              setup.sh          webots_ros2_msgs
```

then everything is as it should and you can continue. Otherwise, you should wait or perhaps something went wrong. The important part here is that you see the four packages `assignment_1`, `assignment_2`, `assignment_3`, and `assignment_4`.

# Restart the VM

During the setup of the VM a lot of packages was installed. To ensure all of them work as expect it is recommended to restart the VM. You can do this by running the command:

```sh
multipass exec wasp -- sudo reboot
```

When it has booted up again (should only take 10-20 seconds), you can run:

```sh
multipass exec wasp -- cloud-init status
```

If everything is as it should, you should see the output:

```sh
status: done
```

If you instead see:

```sh
exec failed: ssh connection failed: 'Socket error: Connection reset by peer'
```

then it is still rebooting, so you need to wait a little longer.

You can check the status of the VM by running:

```sh
multipass info wasp
```

it will say `Restarting` while rebooting.