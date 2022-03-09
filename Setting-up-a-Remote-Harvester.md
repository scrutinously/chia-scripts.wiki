# Remote Harvesters
The purpose of the remote harvester is to spread the load of handling many plots to multiple machines, without the need to run a full node on each of those machines. It is not a good idea to run multiple farming full nodes on the same local network due to potential communication issues.
## Common Setups
Some people have a dedicated farmer and a dedicated plotter, then move the filled drives from the plotter to the farmer. To take advantage of the plots that are sitting on the drive while being filled, you could set up the plotter as a remote harvester to report any proofs in the plots that are on the disk.

To establish this, we follow the guide available here: https://github.com/Chia-Network/chia-blockchain/wiki/Farming-on-many-machines
## Getting Started
1) To start off you need at least two systems, the IP address of your currently farming computer, and the private ssl certificates from your farmer, which you can put on a thumb drive for this purpose.\
To get the certificate files, on your _Farming machine_ navigate to the .chia directory's ssl folder, located at:\
**Linux**: `/home/<username>/.chia/mainnet/config/ssl`\
**Windows**: `C:\Users\<username>\.chia\mainnet\config\ssl`\
Copy the entire `ca` directory to your thumb drive, or transfer it over the network.

2) On the _Harvester machine_, install chia, but do not start the app. On Linux the best method is to install from source using the instructions [here](https://github.com/Chia-Network/chia-blockchain/wiki/INSTALL#install-from-source). On windows download the same release that is running on your farmer. **Again, do not start the app!**

3) Next we will initialize the install using the certificates from our farmer. On Linux, mount the thumb drive to an easy path. On windows, note the drive letter of the thumb drive, for this example I will be using `G:`.\
**Linux**: If you followed the Install from source instructions above, you should be in the (venv) in chia-blockchain directory, so run `chia init` to generate our initial configuration, then run `chia init -c /path/to/ca`\
**Windows**: open powershell and paste this alias `new-alias chia $ENV:LOCALAPPDATA\chia-blockchain\app-*\resources\app.asar.unpacked\daemon\chia.exe` and then run `chia inti` and then `chia init -c G:\ca` (replacing G:\ with the proper directory to the ca folder we copied).

4) Now edit the config.yaml on the _Harvester machine_ located at .chia/mainnet/config/config.yaml. Scroll down until you find the `harvester:` section and edit the `farmer_peer:` section to look like this (there may be other text between `harvester:` and `farmer_peer:` that is fine, the order does not matter):
```
harvester:
  farmer_peer:
    host: 192.168.1.234
    port: 8447
```
Replacing the fake IP shown above with the IP of your _Farming machine_. Then scroll down until you see `plot_directories: []` also under the harvester section and add any plot directories that you have like so:
```
  plot_directories:
  - /farm/plot1
  - /farm/plot2
  - /farm/plot3
```
or windows drive paths:
```
  plot_directories:
  - D:\plot1
  - E:\plot2
  - F:\plot3
```
You can also add plot directories at any time using `chia plots add -d <directory path>`. Please don't use spaces in your directory names.
## Ready to Start
The harvester is now configured and ready to run. To start the harvester, simply run: `chia start harvester`. After a short while, you should see your harvester's IP appear on your farmer's client. To stop the harvester run `chia stop harvester`.

If the IP and plots of your _Harvester machine_ are not visible on your _Farmer machine_, check your firewall settings to allow ports 8447 and 8448, or on windows firewall, allow access to all the chia.exe processes.

If you would like to run `chia plots check` on your harvester to make sure your plots are valid, since we did not input the 24 word mnemonic it will generate a warning that all of the plots have a farmer public key not on this machine. You can manually compare the farmer public key of the plots to your actual farmer public key (if you do not want to have your 24 word mnemonic installed on the harvester system for security reasons), or you can simply add the 24 words to this machine with `chia keys add` or put your 24 words into a text file and run `chia keys add -f <path to text file>`.