to change swapiness you can do this 

`echo "vm.swappiness=10" | sudo tee /etc/sysctl.d/99-swap.conf`

and check with 

`sudo sysctl -p /etc/sysctl.d/99-swap.conf`