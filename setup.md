# Setup Guide for Me-In-1GB-Nutshell
This is the guideline for setting up the single board controller, using radxa zero 2 as an example


## 1 Install Armbian
Download [Armbian Imager](https://imager.armbian.com/#downloads) and select an [image](https://armbian.com/boards/radxa-zero) to burn.

When burning, write the wifi and password for ssh connection.

## 2 SSH into the board
Use `arp -a` to find the ip address for the board. Then SSH into the board using 
```
ssh radxa@<ip-address>
```
The initial password is `1234`

After ssh into the board, update everything by running 
```
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

## 3 Verify HID Support
To use the single board controller as an input device for phone or laptop, the device has to be an **USB Client**. The following tests verify this support.

Check for the USB Device Controller (UDC). 
```bash
ls /sys/class/udc
```
This should output a controller name (e.g., 20980000.usb or fe980000.usb).

Check Kernel Support for HID Gadgets
1. 
```bash
zcat /proc/config.gz 2>/dev/null | grep CONFIG_USB_CONFIGFS_F_HID || grep CONFIG_USB_CONFIGFS_F_HID /boot/config-$(uname -r)
```
It should return CONFIG_USB_CONFIGFS_F_HID=y or =m, confirming your OS kernel can emulate a keyboard.



## 4 Install llama.cpp
First install cmake
```bash
sudo apt install -y git cmake build-essential python3
```
Then install llama.cpp from [here](https://github.com/ggml-org/llama.cpp). Llama.cpp is an engine for fast llm inference.

```bash
cd ~
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target llama-cli llama-server llama-completion -j 1
./build/bin/llama-cli --help
```

## 5 Clone code from github repo
Only clone the radxa folder.
```bash
https://github.com/jqhisme/Me-In-1GB-Nutshell.git
cd Me-In-1GB-Nutshell
git sparse-checkout radxa/
```

## 6 Run testing inference
Run 
```
python radxa_hid_keyboard.py
```
This should output a series of text on the connected device.

## 7 Setup auto start with systemctl
1. Create a service file
```bash
sudo nano /etc/systemd/system/nutshell.service
```
2. Edit the service file
```
[Unit]
Description=Me-In-1GB-Nutshell
After=network.target

[Service]
Type=simple
User=<your user name>
WorkingDirectory=<your working directory>
ExecStart=/usr/bin/python3 -u /home/radxa/run.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

3. Enable on boot and start it now
```
sudo systemctl daemon-reload
sudo systemctl enable --now nutshell.service
```
