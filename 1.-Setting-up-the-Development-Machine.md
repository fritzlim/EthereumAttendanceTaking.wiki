1. Install Ubuntu Desktop (tested on version 16.04), or Lubuntu (Ubuntu + the LXDE user interface) if you want a light-weight system.
1. Install curl: `sudo apt-get install curl`.
1. Install npm: `curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -` `sudo apt-get install -y nodejs` 
Taken from https://www.rosehosting.com/blog/install-npm-on-ubuntu-16-04/.
1. Install Ganache-cli: `sudo npm install -g ganache-cli` Taken from https://hackernoon.com/ethereum-development-walkthrough-part-2-truffle-ganache-geth-and-mist-8d6320e12269.
1.  Install truffle: `sudo npm install -g truffle` Taken from https://hackernoon.com/ethereum-development-walkthrough-part-2-truffle-ganache-geth-and-mist-8d6320e12269.

****

#### Optional - Using Sublime Text to open and edit Solidity code

Download Sublime Text from https://www.sublimetext.com/download (as of this writing, version 3 is the latest). For Linux, download the 64-bit tarball.
1. If you're running Lubuntu (i.e. Ubuntu + LXDE GUI), extract the tarball to e.g. your Desktop, and click inside the folder. Double-click the `sublime_text` file to launch Sublime Text.
1. If you're running Ubuntu Desktop, you'll be prompted to install the tarball after it downloads. Allow the installation, and then click on its icon to launch it.

Once Sublime Text is installed, for Solidity syntax highlighting, we need to add the Ethereum package by doing the following:
1. Select Tools -> "Install Package Control..."
2. Select Tools -> Command Palette...
3. Search for and install "Package Control: Install Package"
4. Search for and install the "Ethereum" package
5. Open a Solidity file
6. Click on the bottom right (the extensions selector) and choose "Solidity". Sublime Text will highlight the Solidity code.