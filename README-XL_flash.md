# XL_flash Update Process

Process to update firmware on PXIe-EVR-300.

# Prerequisites

* Exactly one PXIe-EVR-300 installed
* Linux host
* GCC Compiler and toolchain
* Linux kernel headers for running image

# Build

```sh
git clone https://github.com/jpietari/mrf-linux-driver
git clone https://github.com/jpietari/mrf-linux-api

make -C mrf-linux-driver
make -C mrf-linux-api
```

# Load and test

Read back current contents of flash.

```sh
sudo insmod mrf-linux-driver/pci_mrfevr.ko

sudo ./mrf-linux-api/api/XL_flash -d /dev/era1 > readback.bin
```

If successful, this 16 MB file `readback.bin` will contain two Xilinx Bitstreams.
The recovery image at offset 0, and the updatable image at offset `0x00c00000`.

# Erase and update

Erase updatable image area (`-e3` and `-p3`), and program new bitstream file (`update.bit`).

```sh
sudo ./mrf-linux-api/api/XL_flash -e3 /dev/era1

cat update.bit \
 | sudo ./mrf-linux-api/api/XL_flash -p3 /dev/era1
```

The readback step may be repeated to confirm that the contents of the flash has been updated.
