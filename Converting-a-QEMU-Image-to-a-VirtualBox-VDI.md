### Converting a QEMU Image to a VirtualBox VDI
<hr>

1. **Convert QEMU image to raw image**

    Convert the QEMU image to a raw/dd image using the **qemu-img** utility.
    `emu-img convert  qemudisk.img -O raw  qemudisk.raw`
    <sup>_(Qemu disk maybe of q2cow extension)_</sup>
<br>

2. **Convert the RAW image into a VDI image** 

    `VBoxManage convertfromraw qemudisk.raw --format vdi  vbox.vdi
    `
<br>

3. **Compact the image**

    Smaller images are better! It is likely the image is already compact; however this also doubles as an integrity check.
    `VBoxManage modifyhd vbox.vdi --compact`
<br>

4. **Cleanup**

    Throw away the intermediate raw image and backup the image we started with for <u>**_archive purposes!_**</u>

    `rm qemudisk.raw`
<br>

5. **Generate a new UUID for VDI disk**

   This is a proactive measure to prevent possibility of duplicate disk error.
   `VBoxManage internalcommands sethduuid vbox.vdi` 

***
**Resources**

- [**WhiteMice**](http://www.whitemiceconsulting.com/node/37): http://www.whitemiceconsulting.com/node/37
- [**Oracle VM VirtualBox Documentation**](https://www.virtualbox.org/manual/UserManual.html): https://www.virtualbox.org/manual/UserManual.html


