As we will use a VM, you need to enable virtualization. It is usually done in your systems UEFI, EFI, or BIOS; look for settings labelled _Virtualization_, _Virtualization Technology_, _VT-x_, _VT-d_, _Extended Page Tables_, _EPT_, _Vanderpool_, _AMD-V_, _SVM_, _SVM Mode_, _VMX_, etc.

# Check if Virtualization is Enabled

You can check if virtualization is enabled following the instructions below for your operating system.

## Linux

Run the command:

```sh
lscpu | grep "Virtualization"
```

If you see output similar such as:

```sh
Virtualization: AMD-V
```

on AMD platform or

```sh
Virtualization: VT-x
```

on Intel platform, then virtualization should be enabled.

If the above did not work you can also try:

```sh
grep --color -E "vmx|svm" /proc/cpuinfo
```

if you see output then virtualization should be enabled.

## macOS

Depending on if you have an Intel-based or Apple-based Mac:

### Apple silicon

Should be enabled.

### Intel

Run the command:

```sh
sysctl -a | grep -o VMX
```

If you see `VMX` in the output then it should be enabled.

## Windows

On Windows you need to check if both virtualization is enabled and if Hyper-V is running. To check if virtualization is enabled, run the command:

```sh
systeminfo | findstr /i "virtualization"
```

If you see output such as:

```sh
Virtualization Enabled In Firmware: Yes
```

then it should be enabled.

To check if Hyper-V is running, run the command:

```sh
Get-Service vmcompute
```

If you see output such as:

```
Status   Name               DisplayName
------   ----               -----------
Running  vmcompute          Hyper-V Host Compute Service
```

then Hyper-V is running. Otherwise, you need to enable it (see below for instructions).

# Enable Virtualization

If virtualization is not enabled on your computer, please follow the instructions below for your OS to enable it. You may need to ask **your** IT support to allow to use it.

**NOTE:** Enable AMD IOMMU or Intel VT-d, if the options are available. AMD IOMMU and Intel VT-d are used for PCI device assignment. 

## Linux

It differs depending on your computer. Below we link to some of the most popular brands instructions.

### Acer

[How to Enable Virtualization Technology on Acer Products](https://community.acer.com/kb/articles/14750)

### Asus

AMD CPU
[\[Notebook\] How to enable or disable AMD Virtualization (AMD-V™) technology?](https://www.asus.com/support/faq/1043992/)

Intel CPU (laptop) [\[Notebook\] How to enable or disable Intel® Virtualization Technology (VT-x)?](https://www.asus.com/support/faq/1043181/)

Intel CPU (desktop) [\[Motherboard\] How to enable Intel(VMX) Virtualization Technology in the BIOS](https://www.asus.com/support/faq/1043786/)

### Dell

[How To Enable or Disable Hardware Virtualization on Dell Computers](https://www.dell.com/support/kbdoc/en-uk/000195978/how-to-enable-or-disable-hardware-virtualization-on-dell-systems?lwp=rt)

### HP

[HP PCs - Enable Virtualization Technology in the BIOS](https://support.hp.com/us-en/document/ish_5637142-5637191-16)

### Lenovo

[How to enable Virtualization Technology on Lenovo PC computers](https://support.lenovo.com/se/en/solutions/ht500006)

### Microsoft

Virtualization is already enabled on Surface devices.

### Other

If your PC manufacturer is not listed, you will need to find the instructions on your own. They should (hopefully be on their website).

## macOS

Could only find information saying it should be enabled. Please let us know if this was not the case for you so we can update this.

## Windows

Please see [Microsoft's instructions](https://support.microsoft.com/en-us/windows/enable-virtualization-on-windows-c5578302-6e43-4b4b-a449-8ced115f58e1) for how to enable virtualization.

You will most likely also need to enable Hyper-V; you can do so by following [Microsoft's guide for enabling Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-hyper-v?tabs=powershell&pivots=windows).
