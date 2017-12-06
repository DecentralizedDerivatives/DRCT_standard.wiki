Dynamic Rate Cash Transaction (DRCT) Tokens are standardized contracts for trading risk and hedging exposure to underlying reference rates.  

If you have questions, ask us on Slack: https://deriveth.slack.com/

Factory Contracts on Ropsten:

      ETH/USD:0x4870a9da5999209e03a70f48ec4eca924d3f6fe2

Oracle Methodology can be found at:
https://github.com/DecentralizedDerivatives/Oracles

Documentation is noted for acting as the operator (DDA's role) and also entering both sides of the contract.  Specific contract details are laid out for ease of use regardless of dev environment.  If you wish to simply enter a contract without a deep dive into the underlying solidity, you can use our DApp at drct.decentralizedderivatives.org.  

***
For ease of use, an 'everything' file has been created containing all contracts in the DRCT_standard library. 

        https://github.com/DecentralizedDerivatives/DRCT_standard/everything.sol

Now follow the instructions for each part:


**Setting up the environment**

If one is accessing the contracts via the DApp or by way of an already deployed Factory contract, these steps will have been done for you.   

Create the Oracle

    Oracle Contracts provide the reference rates for the contract.  Our oracle contract uses daily UNIX timestamp values as keys for specific values.   

        create Oracle();

   For testing, you can also store values in the contract.  

        oracle.StoreDocument(1543881600, 1000);
        oracle.StoreDocument(1544486400,1200);


Create the Base Tokens
    A DRCT token is structured as trading one token for another at some future date, based upon the change in the underlying reference rate.  We need to set the two tokens we are trading (aka our base tokens).  For ease of use, one can use two separate wrapped Ether contracts.

     create WrappedEther();
     create WrappedEther():


Create Factory Contract
     
     The factory contract is the base of the system.  It holds the standardized variables and is called to create new contracts and create new DRCT tokens for the user.  

    create Factory();

Create DRCT Tokens

    The DRCT tokens are the ERC20 tokens that represent the specific shares in a contract.  Since the contracts are standardized at the factory level, the DRCT tokens are interchangeable within the same DRCT token address (it does not matter what specific contract the DRCT token maps to). The token contract is expanded from normal ERC20 tokens to track the number and address of holders for use by the operator when paying out the contracts. 

    create DRCT_Token(factory_address); 

Create Deployer
    Due to gas limits on the network, the Factory contract could not hold all functionality.  For this reason, the Deployer contract holds the task of deploying a new swap and is called by the factory contract.  

       create Deployer(factory_address);


Create UserContract
    For wrapped Ether contracts, when creating a contract, it was required to deploy a contract from the Factory, wrap your Ether,  Enter specific details of the contract, and then transfer your wrapped Ether to the contract.  In order to reduce the number of execution steps, the user contract reduces this step to deploy contract and then enter using the User Contract.  

    create UserContract();
    UserContract.setFactory(factory_address);

Set Factory Variables
    
    Factory.setStartDate(unixTimestamp) //e.g.1543881600

Other variables not discussed previously include the token ratio, duration and multiplier.  The token ratio's simplify the number of DRCT tokens per base token.  For wrapped Ether, one Ether gets you 1e18 tokens.  To simplify this, we create a token ratio of 1e15 which means that for every one Ether worth of wrapped Ether, the party gets 1000 DRCT tokens.  The duration is the number of days the contract lasts (from the start date onward).  The multiplier is the number by which the reference rate is multiplied by.  Note that this also limits the contract in terms of potential upside/downside.  A multiplier of 10 means that if the underlying rate moves by 5%, the contract pays out based on a 50% change in the reference rate.  Since contracts are capped at a 100% move in either direction, a multiplier of 10 will be capped at moves of 10%.  

    Factory.setVariables(tokenRatio1,tokenRatio2,duration,multiplier) // e.g."1000000000000000","1000000000000000",7,2

    Factory.setBaseTokens(WrappedEther_address1,WrappedEther_address2);
    Factory.setOracleAddress(Oracle_address);
    Factory.settokens(DRCT_token_address1,DRCT_token_address2);  //first token is long address, second is short
    Factory.setUserContract(UserContract_address);
    Factory.setDeployer(Deployer_address);

**Creating and Entering contracts**
    
     Factory.deployContract();

    Parties can now either enter the contract manually by going to the swap on their own, or they can use the userContract.  If a party enters manually, they will be required to transfer the base tokens to the contract before DRCT tokens can be issued.  The UserContract simplifies this process.  The variables one needs to enter are: the contract address from the previous step, the amount of baseTokens for each side (they can be different), the amount of premium (in wei)(this is just a payment to the other side to incentivize liquidity), and then whether or not you are long or short (true is long, false is short).

    UserContract.Initiate(contractAddress,baseToken_amountA,baseToken_amountB,premium,isLong);  //eg ("0x4c40e94a0f53747a4323cadeba4c995327fdee3b","10000000000000000000","10000000000000000000",0,true)


Once entered, a party must enter the other side.  They can either do this manually via the TokentoTokenSwap contract, or they can use the UserContract as below.  If done manually, one of the parties must manually 'tokenize()' the contracts in order to use the DRCT_tokens.  Note the variables for amount of base tokens must match the Initiating party's and the isLong must be opposite the initiating party's choice. Note that the entering party cannot be same address as the original party. 

    UserCotnract.Enter(baseToken_amountA,baseToken_amountB,isLong,contractAddress)

The users now have DRCT_tokens in the addresses specified for the long/short tokens in the Factory contract.  

**Contract completion and redemption**

   The swap must be manually paid out after the end date.  The contract loops through all token holders in the DRCT_token and then pays out the swap based upon who is holding the tokens.  Once the tokens are paid out, the parties can then cash out or redeem their wrapped Ether (or they are now holding the base Token). 

      TokentoTokenSwap.forcePay();


     WrappedEther.withdraw(amount);  //enter amount in wei



