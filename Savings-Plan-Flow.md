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
* The script by default uses the `airtel-ug-savings` plan and is currently configured to the `pandora planet`.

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


#### 1. PRODUCT REGISTRATION
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE/registration`
<br/>
#####INPUT PARAMATERS
* MSISDN: <br/>
  Desired MSISDN to be created / included in the request.

* PRODUCT_CODE: <br/>
    Product code linked to product. In the postman example it is airtel-ug-savings

* LANGUAGE: <br/>
    Language used in the particular country (example: "en")

#####INPUT BODY
```json
{
    "customer": {
        "language": LANGUAGE,
        "msisdn": MSISDN
    }
}
```

***

#### 2. SAVINGS PLAN: CREATION
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE/plan`
<br/>
#####INPUT PARAMATERS
* MSISDN: <br/>
    Desired MSISDN to be used (must exist)

* PRODUCT_CODE: <br/>
    Product code linked to product. In the postman example it is `airtel-ug-savings`

* AMOUNT: <br/>
    Deposit amount in cents

* REASON: <br/>
    Savings Reason

#####INPUT BODY
```json
{
    "deposit_amount_in_cents": AMOUNT,
    "saving_reason": REASON
}
```

***

#### 3. SAVINGS PLAN: DEPOSIT
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE/plan/deposit`
<br/>
#####INPUT PARAMATERS
* MSISDN: <br/>
    MSISDN you want to use

* PRODUCT_CODE: <br/>
    Product code linked to product. In the postman example it is airtel-ug-savings

* AMOUNT: <br/>
    Deposit Amount in cents

#####INPUT BODY
```json
{
    "deposit_amount_in_cents": AMOUNT
}
````

***

#### 4. SAVINGS PLAN: WITHDRAWAL
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE:/plan/withdraw`
<br/>
#####INPUT PARAMATERS
* MSISDN:<br/>
    MSISDN you want to use

* PRODUCT_CODE: <br/>
    Product code linked to product. In the postman example it is airtel-ug-savings

* AMOUNT: <br/>
    Withdrawal amount in cents

#####INPUT BODY
```json
{
    "withdraw_amount_in_cents": AMOUNT
}
```

***

#### 5. SAVINGS PLAN: CLOSURE
POST
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/airtel-ug-savings/plan/closure`
<br/>

#####INPUT PARAMATERS
* MSISDN: <br/>
    MSISDN you want to use

* PRODUCT_CODE: <br/>
    Product code linked to product. In the postman example it is airtel-ug-savings

* AMOUNT: <br/>
    Withdrawal amount in cents

***

#### 6. CUSTOMER PRODUCT STATUS
GET
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE`
<br/>
#####INPUT PARAMATERS
* MSISDN: <br/>
    MSISDN you want to use

* PRODUCT_CODE: <br/>
    Product code linked to product. In the postman example it is airtel-ug-savings

***

#### 7. STATEMENT
GET
<br/>
`URL = ../api/customers/msisdn:MSISDN/products/PRODUCT_CODE/plan/statement`
<br/>
##### INPUT PARAMATERS
* MSISDN: <br/>
    MSISDN you want to use

* PRODUCT_CODE: <br/>
    Product code linked to product. In the postman example it is `airtel-ug-savings`

***

#### 8. CALLBACK (MOCKING HERMES PESA)
POST
<br/>
`URL = ../api/external_requests/REQUEST_ID/callback`
<br/>

##### INPUT PARAMATERS
* STATUS: <br/>
    Wezatele status, Example "succeeded"

* MNO_STATUS: <br/>
    Example "200"

* MNO_MESSAGE: <br/>
    Example "Success"

* REQUEST_ID: <br/>
    Request id from the external_request table linked to the create savings plan request

* AMOUNT: <br/>
    Optional, depending on the action

#####INPUT BODY
```json
{
    "wezatele_status": STATUS,
    "mno_status": MNO_STATUS:,
    "mno_message": MNO_MESSAGE,
    "request_id": REQUEST_ID,
    "amount": AMOUNT
}
```

***
