#Overview
1. Scripts and resources
    * Postman
    * SQL scripts (savings related)
2. API calls
    * Product registration
    * Savings plan: Creation
    * Savings plan: Deposit
    * Savings plan: Withdrawal
    * Savings plan: Closure
    * Customer product status
    * Statement
    * Callback (Mocking HERMES PESA)

***

# Scripts and resources
### Postman
* Copy the following [SCRIPT](https://github.com/africanfinancebusiness/console/wiki/Postman-script-for-Savings-Plan) 
 into postman. 
* The script by default uses the `
***
airtel-ug-savings` plan and is currently configured to the `pandora planet`.

### SQL scripts
```sql
# SQL RO FIND THE MOST RECENT EXTERNAL_REQUESTS
SELECT 
    *
FROM
    external_requests
WHERE
    id IN (SELECT MAX(id) FROM external_requests)
```

```sql
# SQL TO FIND CUSTOMER PRODUCT STATUS DETAIL
SELECT 
    spc.deposit_limit,
    spc.minimum_deposit,
    spc.minimum_withdrawal,
    spf.action,
    spf.action_fee,
    spf.fee_in_cents,
    spc.initial_deposit_amounts,
    spc.bonus_payout_day_of_month,
    sp.saving_reason,
    ac.balance
FROM
    mobile_members mm
        JOIN savings_plans sp ON mm.id = sp.mobile_member_id
        JOIN savings_product_configurations spc ON spc.product_code = sp.product_code 
            AND spc.provider_code = sp.provider_code
        JOIN savings_plan_fees spf ON spf.product_code = sp.product_code 
            AND spf.provider_code = sp.provider_code 
            AND spf.cycle = sp.cycle
        JOIN accounting_accounts ac ON ac.accounting_entity_id = sp.id
WHERE
    msisdn = PLACE_VALUE_HERE
```

```sql
# SQL TO FIND STATEMENT DETAIL
SELECT 
    sp.status,
    att.transaction_type,
    amount,
    sp.cycle,
    att.accounting_transaction_entity_id,
    att.agent,
    att.created_at,
    att.description,
    att.id,
    att.manual
FROM
    mobile_members mm
        JOIN
    savings_plans sp ON mm.id = sp.mobile_member_id
        JOIN
    accounting_transactions att ON att.accounting_transaction_entity_id = sp.id
        JOIN
    accounting_accounts ac ON ac.accounting_entity_id = sp.id
        JOIN
    accounting_entries ae ON ae.accounting_transaction_id = att.id
        AND ae.accounting_account_id = ac.id
WHERE
    msisdn = PLACE_VALUE_HERE
```

```sql
# SQL TO FIND LOOK AT THE PRODUCT REGISTRATION
SELECT 
    *
FROM
    mobile_members mm
        JOIN product_registrations pr ON mm.id = pr.mobile_member_id
WHERE
    msisdn = PLACE_VALUE_HERE
```

```sql
# SQL TO FIND LOOK AT THE SAVING PLAN
SELECT 
    sp.*
FROM
    mobile_members mm
        JOIN savings_plans sp ON mm.id = sp.mobile_member_id
WHERE
    msisdn = PLACE_VALUE_HERE
```

```sql
# SQL TO FIND LOOK AT THE ACCOUNTING TRANSACTIONS
SELECT 
    att.*
FROM
    mobile_members mm
        JOIN savings_plans sp ON mm.id = sp.mobile_member_id
        JOIN accounting_transactions att ON att.accounting_transaction_entity_id = sp.id
WHERE
    msisdn = PLACE_VALUE_HERE
```

```sql
# SQL TO FIND LOOK AT THE ACCOUNTING ACCOUNTS
SELECT 
    ac.*
FROM
    mobile_members mm
        JOIN savings_plans sp ON mm.id = sp.mobile_member_id
        JOIN accounting_accounts ac ON ac.accounting_entity_id = sp.id
WHERE
    msisdn = PLACE_VALUE_HERE
```


```sql
# SQL TO FIND LOOK AT THE ACCOUNTING ENTRIES
SELECT 
    ae.*
FROM
    mobile_members mm
        JOIN savings_plans sp ON mm.id = sp.mobile_member_id
        JOIN accounting_transactions att ON att.accounting_transaction_entity_id = sp.id
        JOIN accounting_entries ae ON ae.accounting_transaction_id = att.id
WHERE
    msisdn = PLACE_VALUE_HERE
```


```sql
# SQL TO FIND LOOK AT THE ENTITY ACTIONS
SELECT 
    ea.*
FROM
    mobile_members mm
        JOIN savings_plans sp ON mm.id = sp.mobile_member_id
        JOIN entity_actions ea ON ea.entity_id = sp.id
WHERE
    msisdn = PLACE_VALUE_HERE
```
***
# API Calls


####Create Product Registration 
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE/registration`
<br/>
#####Input Params
MSISDN: MSISDN you want to create
<br/>
PRODUCT_CODE: Product code linked to product. In the postman example it is airtel-ug-savings
<br/>
LANGUAGE: Example "en"
#####Input Body
`{
 "customer": {
 "language": LANGUAGE,
 "msisdn": MSISDN
 }
}`

***

####Create Savings Plan
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE/plan`
<br/>
#####Input Params
MSISDN: MSISDN you want to use
<br/>
PRODUCT_CODE: Product code linked to product. In the postman example it is airtel-ug-savings
<br/>
AMOUNT: Deposit Amount in cents
<br/>
REASON: Savings Reason
#####Input Body
`{
 "deposit_amount_in_cents": AMOUNT,
 "saving_reason": REASON
}`

***

####Deposit into Savings Plan 
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE/plan/deposit`
<br/>
#####Input Params
MSISDN: MSISDN you want to use
<br/>
PRODUCT_CODE: Product code linked to product. In the postman example it is airtel-ug-savings
<br/>
AMOUNT: Deposit Amount in cents
#####Input Body
`{
 "deposit_amount_in_cents": AMOUNT
}`

***

####Withdrawal from Savings Plan 
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE:/plan/withdraw`
<br/>
#####Input Params
MSISDN: MSISDN you want to use
<br/>
PRODUCT_CODE: Product code linked to product. In the postman example it is airtel-ug-savings
<br/>
AMOUNT: Withdrawal Amount in cents
#####Input Body
`{
 "withdraw_amount_in_cents": AMOUNT
}`

***

####Closure of Savings Plan 
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/airtel-ug-savings/plan/closure`
<br/>
#####Input Params
MSISDN: MSISDN you want to use
<br/>
PRODUCT_CODE: Product code linked to product. In the postman example it is airtel-ug-savings
<br/>
AMOUNT: Withdrawal Amount in cents

***

####Customer Product Status
GET
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE`
<br/>
#####Input Params
MSISDN: MSISDN you want to use
<br/>
PRODUCT_CODE: Product code linked to product. In the postman example it is airtel-ug-savings

***

####Statement
GET
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE/plan/statement`
<br/>
#####Input Params
MSISDN: MSISDN you want to use
<br/>
PRODUCT_CODE: Product code linked to product. In the postman example it is airtel-ug-savings

***

####Callback (When HERMES PESA calls need to be mocked)
POST
<br/>
`URL = ../api/external_requests/REQUEST_ID/callback`
<br/>
#####Input Params
STATUS: Wezatele status, Example "succeeded"
<br/>
MNO_STATUS: Example "200"
<br/>
MNO_MESSAGE: Example "Success"
<br/>
REQUEST_ID: Request id from the external_request table linked to the create savings plan request
<br/>
AMOUNT: Optional, depending on the action
#####Input Body
`{
 "wezatele_status": STATUS,
 "mno_status": MNO_STATUS:,
 "mno_message": MNO_MESSAGE,
 "request_id": REQUEST_ID,
 "amount": AMOUNT
}`

***

####SQL to find the most recent external_requests
select *
from external_requests
<br/>
where id in (
select max(id)
from external_requests)`

***

####SQL to find customer product status detail
select spc.deposit_limit,spc.minimum_deposit, spc.minimum_withdrawal,spf.action action_fee ,spf.fee_in_cents,spc.initial_deposit_amounts, spc.bonus_payout_day_of_month,sp.saving_reason, ac.balance
<br/>
from mobile_members mm  
join savings_plans sp on mm.id = sp.mobile_member_id
<br/>join savings_product_configurations spc on spc.product_code = sp.product_code and spc.provider_code = sp.provider_code
<br/>
join savings_plan_fees spf on spf.product_code = sp.product_code and spf.provider_code = sp.provider_code and spf.cycle = sp.cycle 
<br/>
join accounting_accounts ac on ac.accounting_entity_id= sp.id
<br/>
where msisdn = PLACE_VALUE_HERE

***

####SQL to find statement detail
select sp.status,att.transaction_type,amount,sp.cycle, att.accounting_transaction_entity_id, att.agent, att.created_at, att.description,att.id,att.manual
<br/>
from mobile_members mm  
join savings_plans sp on mm.id = sp.mobile_member_id
<br/>
join accounting_transactions att on att.accounting_transaction_entity_id = sp.id
<br/>
join accounting_accounts ac on ac.accounting_entity_id= sp.id
<br/>
join accounting_entries ae on ae.accounting_transaction_id = att.id and ae.accounting_account_id = ac.id
<br/>
where msisdn = PLACE_VALUE_HERE

***

####SQL to find look at the product registration
select *
<br/>
from mobile_members mm 
<br/>
join product_registrations pr on mm.id = pr.mobile_member_id
<br/>
where msisdn = PLACE_VALUE_HERE

***

####SQL to find look at the saving plan
select sp.*
<br/>
from mobile_members mm
<br/>
join savings_plans sp on mm.id = sp.mobile_member_id
<br/>
where msisdn = PLACE_VALUE_HERE

***

####SQL to find look at the accounting transactions
select att.*
<br/>
from mobile_members mm  
join savings_plans sp on mm.id = sp.mobile_member_id
<br/>
join accounting_transactions att on att.accounting_transaction_entity_id = sp.id
<br/>
where msisdn = PLACE_VALUE_HERE

***

####SQL to find look at the accounting accounts
select ac.*
<br/>
from mobile_members mm  
join savings_plans sp on mm.id = sp.mobile_member_id
<br/>
join accounting_accounts ac on ac.accounting_entity_id= sp.id
<br/>
where msisdn = PLACE_VALUE_HERE

***

####SQL to find look at the accounting entries
select ae.*
<br/>
from mobile_members mm
join savings_plans sp on mm.id = sp.mobile_member_id
<br/>
join accounting_transactions att on att.accounting_transaction_entity_id = sp.id
<br/>
join accounting_entries ae on ae.accounting_transaction_id = att.id
<br/>
where msisdn = PLACE_VALUE_HERE

***

####SQL to find look at the entity actions
select ea.*
<br/>
from mobile_members mm  
join savings_plans sp on mm.id = sp.mobile_member_id
<br/>
join entity_actions ea on ea.entity_id = sp.id
<br/>
where msisdn = PLACE_VALUE_HERE
***

***

***

***
