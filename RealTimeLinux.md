# Setting up real-time Linux kernel instructions
These instructions are summarized and mostly adapted from [Setting up the real-time kernel](https://frankaemika.github.io/docs/installation.html). 

In some robot control circumstances (e.g., controlling Franka robot via `libfranka`), the controller program on the workstation PC must run with real-time priority under a `PREEMPT_RT` kernel. This instruction describes the procedure of patching a kernel to support `PREEMPT_RT` and creating an installation package.
> Note: NVIDIA binary drivers are not supported on `PREEMPT_RT` kernels.

First, install the necessary dependencies:

`apt-get install build-essential bc curl ca-certificates fakeroot gnupg2 libssl-dev lsb-release`

Then, you have to decide which kernel version to use (just FYI that the latest stable version we'are using is `4.13.13-rt5`). To find the one you are using currently, use `uname -r`. Real-time patches are only available for select kernel versions, see [here](https://www.kernel.org/pub/linux/kernel/projects/rt/). It is recommended choosing the version closest to the one you currently use (i.e., the generic kernel on your machine). The following commands assume the `4.14.12` kernel version with the `4.14.12-rt10` patch. If you choose a different version, simply substitute the numbers. Having decided on a version, use curl to download the source files one by one:

`curl -SLO https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.14.12.tar.xz`

`curl -SLO https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.14.12.tar.sign`

`curl -SLO https://www.kernel.org/pub/linux/kernel/projects/rt/4.14/older/patch-4.14.12-rt10.patch.xz`

`curl -SLO https://www.kernel.org/pub/linux/kernel/projects/rt/4.14/older/patch-4.14.12-rt10.patch.sign`

And decompress them with:

`xz -d linux-4.14.12.tar.xz`

`xz -d patch-4.14.12-rt10.patch.xz`

## Verifying file integrity

The `.sign` files can be used to verify that the downloaded files were not corrupted or tampered with. The steps shown here are adapted from the Linux Kernel Archive , see the linked page for more details about the process.

You can use `gpg2` to verify the `.tar` archives:

`gpg2 --verify linux-4.14.12.tar.sign`

If your output is similar to the following:

> `$ gpg2 --verify linux-4.14.12.tar.sign`

> `gpg: assuming signed data in 'linux-4.14.12.tar'`

> `gpg: Signature made Fr 05 Jan 2018 06:49:11 PST using RSA key ID 6092693E`

> `gpg: Can't check signature: No public key`

You have to first download the public key of the person who signed the above file. As you can see from the above output, it has the ID `6092693E`. You can obtain it from the key server:

`gpg2  --keyserver hkp://keys.gnupg.net --recv-keys 0x6092693E`

Similarly for the patch:

`gpg2 --keyserver hkp://keys.gnupg.net --recv-keys 0x2872E4CC`

Note that keys for other kernel version might have different IDs, you will have to adapt accordingly.

Having downloaded the keys, you can now verify the sources. Here is an example of a correct output:

> `$ gpg2 --verify linux-4.14.12.tar.sign`

> `gpg: assuming signed data in 'linux-4.14.12.tar'`

> `gpg: Signature made Fr 05 Jan 2018 06:49:11 PST using RSA key ID 6092693E`

> `gpg: Good signature from "Greg Kroah-Hartman <gregkh@linuxfoundation.org>" [unknown]`

> `gpg:                 aka "Greg Kroah-Hartman <gregkh@kernel.org>" [unknown]`

> `gpg:                 aka "Greg Kroah-Hartman (Linux kernel stable release signing key) <greg@kroah.com>" [unknown]`

> `gpg: WARNING: This key is not certified with a trusted signature!`

> `gpg:          There is no indication that the signature belongs to the owner.`

> `Primary key fingerprint: 647F 2865 4894 E3BD 4571  99BE 38DB BDC8 6092 693E`

See [Linux Kernel Archive](https://www.kernel.org/signature.html) for more information about the warning. To verify the patch, use:

`gpg2 --verify patch-4.14.12-rt10.patch.sign`

## Compiling the kernel

Once you are sure the files were downloaded properly, you can extract the source code and apply the patch:

`tar xf linux-4.14.12.tar`

`cd linux-4.14.12`

`patch -p1 < ../patch-4.14.12-rt10.patch`

The next step is to configure your kernel:

`make oldconfig`

This opens a text-based configuration menu. 

(IMPORTANT!!) When asked for the Preemption Model, make sure you choose the Fully Preemptible Kernel:

> `Preemption Model`

> `1. No Forced Preemption (Server) (PREEMPT_NONE)`

> `2. Voluntary Kernel Preemption (Desktop) (PREEMPT_VOLUNTARY)`

> `3. Preemptible Kernel (Low-Latency Desktop) (PREEMPT__LL) (NEW)`

> `4. Preemptible Kernel (Basic RT) (PREEMPT_RTB) (NEW)`

> `5. Fully Preemptible Kernel (RT) (PREEMPT_RT_FULL) (NEW)`

We recommend keeping other options at their default values. Afterwards, you are ready to compile the kernel. As this is a lengthy process, set the multithreading option `-j` to the number of your CPU cores:

`fakeroot make -j4 deb-pkg`

Finally, you are ready to install the newly created package. The exact names depend on your environment, but you are looking for `headers` and `images` packages without the `dbg` suffix. To install:

`sudo dpkg -i ../linux-headers-4.14.12-rt10_*.deb ../linux-image-4.14.12-rt10_*.deb`

## Verifying the new kernel

Restart your system. The Grub boot menu should now allow you to choose your newly installed kernel. To see which one is currently being used, see the output of the `uname -a` command. It should contain the string `PREEMPT RT` and the version number you chose. Additionally, `/sys/kernel/realtime` should exist and contain the the number `1`.

## Allow a user to set real-time permissions for its processes

After the `PREEMPT_RT` kernel is installed and running, add a group named _realtime_ and add the user controlling your robot to this group:

`sudo addgroup realtime`

`sudo usermod -a -G realtime $(whoami)`

Afterwards, add the following limits to the _realtime_ group in `/etc/security/limits.conf`:

> `@realtime soft rtprio 99`

> `@realtime soft priority 99`

> `@realtime soft memlock 102400`

> `@realtime hard rtprio 99`

> `@realtime hard priority 99`

> `@realtime hard memlock 102400`

The limits will be applied after you log out and in again.

## Note: 

Please refer to this closed franka_ros issue regarding which realtime kernel to use with Frankas. Currently, UoL Pandas are running 4.13.13-rt5 and Tübingen Pandas are running 4.19.59-rt24

[Franka Panda communication kernel test github issue page](https://github.com/frankaemika/franka_ros/issues/23)

## Trouble Shooting
### Stuck in login loops
These are issues probably because of the open source driver, called nouveau. The issues were not related to the real-time kernel but with graphics and additional displays. We need to switch to the Nvidia driver. If you install the driver with the package you will get to the login screen (the login manager) but then you will fail to see any GUI if you try to login and you will be back to the login screen again. 
The reason is that the package fails to build the kernel module. 
Try the following to reconfigure the Nvidia driver:
1. Press `Ctrl+Alt+F1` to launch the terminal, and then login as the user of your PC.
2. `sudo -s`
3. `export IGNORE_PREEMPT_RT_PRESENCE=1`
4. `dpkg-reconfigure nvidia-384` (Choose a specific working version of Nvidia driver you'd like to reconfigure, you could try 384,370, etc. Also you may find the version numbers from the other PC through `System Settings-Software & Updates-Additional Drivers`.
5. `sudo reboot`

This way you should be able to build the kernel module and get back the GUI (gnome, unity, kde, whatever)

Good Luck :D
