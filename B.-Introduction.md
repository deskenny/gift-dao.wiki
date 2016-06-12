## Current Systems
The central tenant of a traditional gift card system is through retailers offering a discount to the gift card operators. Retailers offer this discount in order to be able to participate in the larger market of the gift card system and secure greater sales through this additional exposure. Typically the gift card operator will secure large discounts from retailers with low volume and slimmer margins from retailers with high volume. Typical discounts range from 35% for holiday and hotel chain vouchers to 2% for high volume online retailers. The retailers must negotiate this discount with the gift card operator and trust that their discount is in line with the relative volume of redemption for their chain.

In addition traditional gift card systems secure revenue through 'breakage'. Breakage occurs when the gift cards remain unspent, through loss or expiry of the card. This puts the consumer at a disadvantage. 

### First lets define some terms
* **Ether redeem card** - Card representing a traditional gift card, typically held by consumers and associated with a users ethereum wallet
* **GiftDAO token** - Token representing participation in the GiftDAO system, typically held by retailers
* **GiftDAO Bank** - An account which stores the ether paid by the consumer until redeem token is spent by consumer
* **Rebate calculation period** - The amount of time over which the rebates are accumulated. This will start at one week, when transactions are low, transitioning to daily and finally reduced eventually to 1 hour as the system grows in popularity. There is a trade off between gas cost of more frequent calculations vs a more predictable return for the participating retailers.
* **Redemption** - The process of presenting a redeem token in exchange for a product.
* **Rebate account** - An ethereum account that is used to temporarily store rebate values.

## The Proposed System
Under the proposed GiftDAO system the discount necessary to be given by the retailer will be an initial 5%. This means that when a consumer presents a "redeem card" for payment for goods, they will immediately receive 95% of the purchase price. The remaining 5% will be stored in a "rebate account". At the end of the rebate calculation period, the retailer will receive an additional rebate in proportion to their control of GiftDAO tokens and the total redemption amounts in the period. In this way, the retailer could potentially reduce the discount they must prefer to the GiftDAO system, to zero and in some circumstances as we will see later, profit. To achieve this they would need to hold the same proportion of GiftDAO tokens as the proportion of their redemptions out of total redemptions for that period. We will illustrate via examples.

This following is a very simple illustration of the retailer rebate system and the GiftDAOs commission of 2%.

> **Example 1**
> Customer A buys a 100 Ether redeem card. The 100 Ether is deposited in the GiftDAO Bank account and the customer receives a 100 ether redeem card associated with their account. When customer A uses their 100 Ether redeem card in "Retailer A"'s online store for 100 Ether's worth of goods, the retailer immediately receives 95 Ether from the GiftDAO Bank. The extra 5 Ether paid by the consumer moves into the rebate account. At the end of the rebate calculation period 60% of the rebate fund, 3 Ether in this single transaction example, is paid into theDAOs reward account. The remaining 40% or 2 ether is paid to the retailer. So for this example the retailer's effective discount was 2%. This would be typical for an amazon sized retailer.

|                                 | Retailer A |    The DAO Reward | Total |   
|--------------------------------:|------------|---------------|-------|
| Ownership                       | 0.1        |               | 0.1   |   
| Sales                           | 100        |               | 100   | 
| Received Immediately            | 95         |               | 95    | 
| Percentage Token Representation | 1          |               | 1     | 
| Rebate Account Contribution     | 5          |               | 5     | 
| Retailer rebate                 | 3          |               | 3     | 
| Total received by Retailer      | 98         |               | 98    |  
| The DAO cut                     |            |   2           |       |  


The following is a balanced example in that retailers had a proportion of redemptions appropriate to their GiftDAO token ownership.
> **Example 2**
> Customer A buys a 600 Ether redeem card. The 600 Ether are deposited in the GiftDAO Bank account and the customer recieves a 600 ether redeem card associated with their account. A total of 100,000,000 GiftDAO exist and Retailer A holds 1,000,000 GiftDAO tokens, which yields an representation of 1%. Retailer B holds 5,000,000 GiftDAO tokens, which yields an representation of 5%. This representation is calculated and recorded for each participating retailer at the start of a rebate calculation period. <br />

When customer A uses their redeem token in "Retailer A"'s online store she purchases 100 Ether's worth of goods, the retailer immediately receives 95 Ether from the GiftDAO Bank. The extra 5 Ether paid by the consumer moves into the rebate account. Customer A then redeems for 500 Ether at Retailer B. Retailer B immediately receives 475 Ether. The extra 25 Ether is paid into the rebate fund. The rebate fund now contains 30 Ether. At the end of the rebate calculation period TheDAO gets 40% of the rebate fund, 12 Ether. Of the remainder 16.66% (3 ether) is paid to Retailer A while 83.333% (15 Ether) goes to retailer B. This means in total for a 100 Ether redemption retailer A received 98 Ether while retailer B for a 500 Ether redemption received 490 Ether or 98% each.

|                                 | Retailer A   | Retailer B   |  The DAO Cut | Total |  
|--------------------------------:|--------------|--------------| -------------|-------|
| Ownership                       | 0.01         | 0.05         |              | 0.06  | 
| Sales                           | 100          | 500          |              | 600   | 
| Received Immediately            | 95           | 475          |              | 570   | 
| Percentage Token Representation | 0.1666666667 | 0.8333333333 |              | 1     | 
| Rebate Account Contribution     | 5            | 25           |              | 30    | 
| Retailer rebate                 | 3            | 15           |              | 18    |  
| Total received by Retailer      | 98           | 490          |              | 588   | 
| The DAO cut                     |              |              |  12          |       |


The following is an unbalanced example in that one retailer has a high proportion of GiftDAO tokens but low number of redemptions. This would be an unusual example as retailers will be motivated to have proportionate GiftDAO tokens to their participation level, but it illustrates an additional retailer benefit.
> **Example 3**
> Customer A buys a 600 Ether redeem card. The 600 Ether are deposited in the GiftDAO Bank account and the customer recieves a 600 ether redeem card associated with their account. A total of 100,000,000 GiftDAO exist and Retailer A holds 10,000,000 GiftDAO tokens, which yields an representation of 10%. Retailer B holds 5,000,000 GiftDAO tokens, which yields an representation of 5%. This representation is calculated and recorded for each participating retailer at the start of a rebate calculation period. <br />

When customer A uses their redeem token in "Retailer A"'s online store she purchases 100 Ether's worth of goods, the retailer immediately receives 95 Ether from the GiftDAO Bank. The extra 5 Ether paid by the consumer moves into the rebate account. Customer A then redeems for 500 Ether at Retailer B. Retailer B immediately receives 475 Ether. The extra 25 Ether is paid into the rebate fund. The rebate fund now contains 30 Ether. At the end of the rebate calculation period TheDAO gets 40% of the rebate fund, 12 Ether. Of the remainder 66% (12 ether) is paid to Retailer A while 33% (6 Ether) goes to retailer B. This means in total for a 100 Ether redemption retailer A received 107 Ether (more than the value of the goods they sold) while retailer B for a 500 Ether redemption received 481 Ether, or 96.2%. 

|                                 | Retailer A   | Retailer B   | The DAO Cut | Total |
|--------------------------------:|--------------|--------------|-------------|-------|
| Ownership                       | 0.1          | 0.05         |             | 0.15  |
| Sales                           | 100          | 500          |             | 600   |
| Received Immediately            | 95           | 475          |             | 570   |
| Percentage Token Representation | 0.6666666667 | 0.3333333333 |             | 1     |
| Rebate Account Contribution     | 5            | 25           |             | 30    |
| Retailer rebate                 | 12           | 6            |             | 18    |
| Total received by Retailer      | 107          | 481          |             | 588   |
| The DAO cut                     |              |              |  12         |       |


It is anticipated that merchants will monitor the levels of participation their retail store are receiving and purchase GiftDAO tokens appropriate to their store. Alternatively merchants will have an option to temporarily acquire, or rent, the voting rights of GiftDAO tokens from holders in the scenario that out right purchasing is not possible.

## Creation of the GiftDAO tokens
On launch all current DTH holders will automatically be awarded GiftDAO tokens (GDT) in exactly the same proportion they currently hold in TheDAO. There are 1165.27 Million DTH so there will be 1165.27 Million GDT which on launch of GiftDAO will be instantly trade-able. Retailers who want to participate in the GiftDAO system will have motivation to purchase these tokens. Ownership of the GiftDAO tokens do not indicate ownership of the system, the system in its entirety is owned by the DAO. GiftDAO tokens are only concerned with the rebate mechanism of the GiftDAO system.

[Next - Actors](https://github.com/deskenny/gift-dao/wiki/C.-Actors)