# ROS Installation
TODO

# Udev Rules Setup

Open `/etc/udev/rules.d/99-vesc.rules` and paste in the following: 
```
KERNEL=="ttyACM[0-9]*", ACTION=="add", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", MODE="0666", GROUP="dialout", SYMLINK+="sensors/vesc"
```

Activate the rules by running
```bash
$ sudo ​udevadm control --reload-rules
$ sudo udevadm trigger​
```

# References
https://f1tenth.readthedocs.io/en/stable/getting_started/firmware/drive_workspace.html#udev-rules-setup