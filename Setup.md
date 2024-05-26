remote-veadotube is a system that allows you to control veadotube running on your computer from your smartphone.

# Setup
- Connect your PC and smartphone to the same local WiFi network
- Start veadotube on your PC and prepare your pingtube avatar
- In veadotube's `program settings`, turn `websocket server` to `on` (if it's not already on)
- Set the server address to `0.0.0.0` . A security dialog will appear asking if you want to allow access from the local network, click OK
- Determine your PC's local IP address
  - Windows: Run `ipconfig` in PowerShell
  - Mac: Run `ifconfig` in Terminal
- On your smartphone, go to http://remote-veadotube.satetsu888.com/

![image](https://github.com/satetsu888/remote-veadotube/assets/941296/fadf91ee-c124-49ee-96c9-6a56abf9965a)



- Enter the local IP address you just found as the host, and the number after the colon in veadotube's `serving at` setting as the port
- Click Connect and a remote controller will appear on your smartphone
