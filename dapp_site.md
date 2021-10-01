# Dapp Site Details

The [user story](https://hackmd.io/@kitblake/By32B4Amt) envisions Emmy going to a DeFi website to get a bridge loan. This fictitious site is similar to [Aave](https://app.aave.com/borrow) or [Nexo](https://platform.nexo.io/) and would have multiple tabs for Deposit, Borrow, Dashboard, About, etc.

We can use the Dapp site’s Home page to display info about our project. Perhaps we’ll put team info on the About page.

Emmy already has an account (which avoids the need to deal with KYC) and assuming she has Metamask in her browser she’ll connect with web3. This is something we could do for real or we could fake it and have static HTML with a ‘connected wallet’ in the upper right corner.

So Emmy is already identified and the Dapp therefore has her identity info like full name and wallet address. She goes to the Borrow page. 

In the story she fills out a form to request the loan. Some of the form fields are prefilled with her id info while others need filling:
> She picked a currency, filled in a loan amount, a duration, and under collateral type she chose “Salary anchor”. She input the Token ID from her salary NFT.

So the form fields are:
- Name [prefilled string]
- Wallet address [prefilled string]
- Currency [select list: DAI, GUSD, SUSD, TUSD, USDC,  ?]
- Duration [select list: 1 week, 2 weeks, 1 month, custom]
- Collateral type [select list: Cryptocurrency, Salary anchor, Securities, Real estate]
  - The following fields are conditional on the chosen collateral type:
    - Token ID [string]
- Submit button [value: Request Loan]

After she submits the form the site comes back with an offer, including Terms & Conditions:
> Your loan is ready! Please carefully review the terms of our contract.<br/>
> Then choose the Proceed (or Modify) button.

When she hits _Proceed_ she’ll be prompted to sign the deal with her wallet. Again, this is something we could implement for real or work around it by doing another pseudo form submission.

Then the site comes back and displays the address of the deployed loan contract, asking Emmy to send her collateral to the contract.

She sends her Salary NFT from her wallet to the contract. That concludes her actions in the story. We do need to implement this :)
