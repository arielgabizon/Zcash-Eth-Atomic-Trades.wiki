API draft:
Assuming for now lock time (number of blocks till lock) is fixed
Will be written in Javascript

Assuming Seller is always ETH side
Buyer is always Zcash side.
Class Trade:
contains addresses:
Z_seller_ad, Z_buyer_ad
E_seller_ad, E_buyer_ad

Z_amount 
E_amount
secret
Z_privkey
E_privkey

E_lock_time - number of blocks from lock when fund unlocked

Z_lock_time - number of blocks from lock when fund unlocked

Constructor taking these parameters.

*Funding the seller side
Seller_Fund()

Calls Ethereum lock function

with E_seller_ad, E_buyer_ad, E_amount, Hash(secret)

Buyer_fund()

Calls Zcash_Fund(Z_seller_ad,Z_buyer_ad,Hash(secret),Z_amount, Z_lock_time)


