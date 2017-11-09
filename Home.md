# dApp Builder Technical Description

The purpose of **dApp Builder** is to bring smart contract technology to the business users who do not necessarily have the technical know-how to create smart contract.

You can think of **dApp Builder** as an online [Microsoft FrontPage](https://en.wikipedia.org/wiki/Microsoft_FrontPage) for smart contracts.

## User Identity

For the purposes of **dApp Builder** we will need to have a strong user identity. This is especially necessary in a corporate/enterprise environment. 

We are not going to develop our own login/password system but instead we will integrate with such such strong identity providers as
1. Google.com (OAUTH)
1. Civic.com (JWT Token)

The user will login into our system using one of these identity providers.

## Once the user has logged into our system, she can do one of the two things:

1. Customize a mobile UI/UX to one of the standard dApps developed by **dApps Builder**. The description of [standard dApps](https://docs.google.com/document/d/1KdFfGUVqlVn-8dqD4gJLaGw7J2g_ey6q_bM_qxKWUBc/edit#heading=h.dv21qbw4rmx9) is available here. In this case we provide to the users something like [Microsoft Frontpage](https://en.wikipedia.org/wiki/Microsoft_FrontPage) for smart contracts.

    The UI/UX of dApp created using such constructor is accessible from:
    1. a mobile device where dApp is integrated as a widget. In this case connection to Blockchain, signing of the transactions, saving of the accounts happens by means built into the widget.
    1. a regular webpage which can be looked at by a regular desktop browser.
In this case for integration with methods of smart contract the user has to use MetaMask or a similar solution.

1. Provide us with an address of user smart contract already published in Ethereum blockchain. In this case we will:

    1. Inspect the address of this smart contract pulling out [Contract Metadata](https://solidity.readthedocs.io/en/develop/metadata.html) and [Application binary Interface](https://solidity.readthedocs.io/en/develop/abi-spec.html).
    1. Automatically create WEBAPI methods under https://dapps.ibuildapp.com accessing the methods of user smart contract
    1. Let user create and publish mobile widgets and templates a-la https://www.ibuildapp.com/ accessing the user's smart contract through our WEBAPI (underneath this WEBAPI will be using [Ethereum Web3 package](https://github.com/ethereum/web3.js/).). These widgets and templates  will be published on [IBuildapp Marketplace](https://ibuildapp.com/marketplace/Templates/?all=1) in a special category of smart contracts with sub-categories for

      	 TODO: insert here the slide with categories  

    In the process of such publishing the user will be able to add a description to her smart contracts, give them a name, an identity and so on.





