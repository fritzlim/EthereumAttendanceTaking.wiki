1. Open 3 terminals. In the first terminal window, navigate into the project folder and run:
    1. `truffle compile`
    1. `truffle migrate`.
1. In the second terminal window, run: `ganache-cli`.
    1. Right-click to copy the account's seed phrase (called the HD Wallet's mnemonic in the ganache-cli output). Note: don't do `ctrl-c` to copy the seed phrase, as this will quit ganache-cli.
1. In the third terminal window, run: `npm run dev`.
    1. A browser window should open up automatically, with the address http://localhost:3000. This is the dApp front end.
    1. If the browser window doesn't open automatically, launch the browser and navigate to http://localhost:3000.
1. You will also need the MetaMask browser extension installed. If you're using Firefox, see https://addons.mozilla.org/en-US/firefox/addon/ether-metamask/. If you're using Chrome, see https://chrome.google.com/webstore/detail/metamask/nkbihfbeogaeaoehlefnkodbefgpgknn?hl=en.
    1. Once the MetaMask browser extension is installed, its icon will be found on the right of the browser address bar. Click on this icon to open MetaMask.
    1. Click on the "Import using account seed phrase" option. Then click inside the Wallet Seed window, and ctrl-v to paste in the seed phrase from ganache-cli.
    1. Enter any password and enter it again. Finally, click the "Restore" button.