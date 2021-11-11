It is assumed that Ubuntu 20.4 LTS is being used on the devlopment machine. This page outlines how to set up VS Code for development on drones on the local network through SSH.
## Set up VS Code
### Download and install VS Code
VS Code can be installed by following the instructions on the [visual studio website](https://code.visualstudio.com/docs/setup/linux), it should be as simple as downloading the .deb file and double clicking to install.

Once Installed there are a few extensions that will make development easier and these should be installed from the extensions tab on the left side of the interface. They are as follows.
* Python
* Pylance
* Remote Development
* Remote - SSH

Once these extensions are installed and the drone has been set up with a static IP address navigate to the remote tab on the left of the interface and click on the + next to 'ssh targets'. Now enter the following where user is the username chosen when Ubuntu was installed on the UP Core companion Computer and ip_address is the static IP address chosen during network configuration.

```sh
ssh user@ip_address
```
