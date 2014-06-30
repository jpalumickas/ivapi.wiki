# Account commands
> Note! You can get information without response prefixes like `ac_`

## Get information about account.

### Request
```rb
Ivapi.client.account.information
```
### Response returns the Hash of account information.

```json
{
  "ac_id":"1",
  "ac_created":"2012-12-12 12:12:12",
  "ac_company":null,
  "ac_name":"Name Surname",
  "ac_occupation":null,
  "ac_code":"",
  "ac_vat":null,
  "ac_address":"Address",
  "ac_city":"",
  "ac_state":null,
  "ac_zip":null,
  "ac_country":"",
  "ac_phone":"",
  "ac_mobile":null,
  "ac_fax":null,
  "ac_email":"name@test.com",
  "ac_bank_account":null,
  "ac_bank":null,
  "ac_bank_code":null,
  "ac_credit":"0",
  "ac_bonus":"0",
  "ac_contacts":[],
  "ac_users":[
    {
      "us_id":"1",
      "us_created":"2009-10-07 21:50:17",
      "us_inactive":"no",
      "us_subuser":"no",
      "us_nick":"foobar",
      "us_description":null
    },
    {
      "us_id":"2",
      "us_created":"2012-11-06 21:06:53",
      "us_inactive":"no",
      "us_subuser":"yes",
      "us_nick":"foobarapi",
      "us_description":"API"
    }
  ]
}
```

### Usage example

```rb
Ivapi.client.account.information.name
# => Name Surname
```

## Get account orders

### Request
```rb
Ivapi.client.account.orders
```
### Response returns the Hash of account orders.

```json
[
  {
    "or_id": "1",
    "or_created": "2011-11-11 11:11:11",
    "or_paid": null,
    "or_series": null,
    "or_number": null,
    "or_cost": "11.11",
    "or_url": "https://saskaitos.iv.lt/"
  },
  {
    "or_id": "2",
    "or_created": "2012-12-12 12:12:12",
    "or_paid": "2012-12-12 13:12:12",
    "or_series": "IV",
    "or_number": "121212",
    "or_cost": "12.12",
    "or_url": "https://saskaitos.iv.lt/"
  },
  {
    "or_id": "3",
    "or_created": "2013-12-13 13:13:13",
    "or_paid": "2013-12-13 14:13:13",
    "or_series": "IV",
    "or_number": "131313",
    "or_cost": "13.13",
    "or_url": "https://saskaitos.iv.lt/"
  }
]
```

### Usage example

```rb
order = Ivapi.client.account.orders.first
order.cost
# => 11.11
```