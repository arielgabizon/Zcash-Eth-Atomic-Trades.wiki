Here's how to setup your development environment to contribute to this project: 

1. Install the Chrome browser.
2. Install MetaMask extension for the Chrome browser.
3. Run the following commands in terminal
    ```
    # Install testrpc client
    npm install -g ethereumjs-testrpc

    # Install truffle framework for DApp development
    npm install -g truffle

    # Install dependencies
    npm install

    # Start testrpc and unlock the first two accounts
    testrpc --secure -u 0 -u 1

    # Deploy hashlock contract to development blockchain (i.e. testrpc)
    truffle migrate

    # start Express app
    npm start
    ```
3. Import private key of the first account in testrpc to your MetaMask wallet
4. Navigate to `http://localhost:3000`