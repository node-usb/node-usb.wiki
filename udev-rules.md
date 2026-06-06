echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="59e3", ATTR{idProduct}=="0a23", MODE="0666"' | sudo tee /lib/udev/rules.d/70-node-usb.rules
sudo udevadm control --reload-rules
sudo udevadm trigger