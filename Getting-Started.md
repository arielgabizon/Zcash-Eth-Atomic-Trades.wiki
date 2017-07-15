# Development
Here's how to setup your development environment to contribute to this project: 

1. Install the Chrome browser.
2. Install [MetaMask](https://metamask.io/) extension for the Chrome browser.
3. Install [Node.js](https://nodejs.org/en/).
4. Install [testrpc](https://github.com/ethereumjs/testrpc) client
    ```
    npm install -g ethereumjs-testrpc
    ```
5. Install [Truffle](http://truffleframework.com/) for DApp development
    ```
    npm install -g truffle
    ```
6. Install dependencies
    ```
    npm install
    ```
7. Start testrpc and unlock the first two accounts
    ```
    testrpc --secure -u 0 -u 1
    ```
8. Deploy contracts to blockchain (i.e. testrpc)
    ```
    truffle migrate
    ```
9. Start [Express](https://expressjs.com/) app
    ```
    npm start
    ```
10. Import private key of the initiator's account in testrpc to your MetaMask wallet
11. Navigate to `http://localhost:3000`