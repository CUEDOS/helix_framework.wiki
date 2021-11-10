The hardware being used for this demonstration is the [PX4 Vision Autonomy Development Kit](https://docs.px4.io/v1.12/en/complete_vehicles/px4_vision_kit.html). This platform provides a ready to fly quadcopter with a pixhawk 4 flight controller and an on board UP Core companion computer. For the purposes of the demonstration some additional setup is required which is detailed in this document.

## Hardware Setup

The only hardware setup required is to install the TBS Crossfire Nano Rx.

1. Solder Header pins to ground, 5V and CH1 pins.
2. Connect Rx header pins to port marked DSM/SBUS RC on Pixhawk 4 with included cable.
3. Bind Rx to radio.
4. Run crossfire lua script on radio, select Nano Rx and change CH1 to sbus.

## Software Setup

Both the Pixhawk and the UP Core companion computer require some software setup for the demonstration.

### Ubuntu Installation on UP Core

1. Follow the tutorial on the [Ubuntu website](https://ubuntu.com/tutorials/create-a-usb-stick-on-ubuntu#1-overview) to create a bootable Ubuntu 20.4 LTS USB Stick.
2. Connect a keyboard, mouse and monitor to the UP Core and insert the USB stick then connect the computer to power.
3. The computer will boot and give the option to try Ubuntu or install it, select install and follow the on screen setup process. Make sure to select 'Minimal Installation' and 'Erase disk and install Ubuntu'.

### Enabling use of the serial port in Ubuntu (IMPORTANT)
By default Ubuntu includes a modem manager which blocks the use of the serial port to communicate with the Pixhawk. This must be removed with the following terminal commands.

```sh
sudo usermod -a -G dialout $USER
sudo apt-get remove modemmanager -y
```

### Enabling SSH
By default ssh is not installed on Ubuntu 20.4 LTS. In order to avoid the need for a monitor keyboard and mouse for each drone in the swarm during development it can be installed and enabled with the following terminal commands.

```sh
sudo apt update
sudo apt install openssh-server
sudo ufw allow ssh
```