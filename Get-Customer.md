Set customer ID and then, execute.
```php 
$customer= new GetCustomer;
$customer->setAPIKey("Your API key");
$customer->setCustomerId('cus_xxxxxxxxxxxx');
$customer->execute();
```

Example output:

```php
object(stdClass)#34 (13) {
  ["id"]=>
  string(20) "cus_xxxxxxxxxxxx"
  ["name"]=>
  string(14) "Customer name"
  ["email"]=>
  string(23) "customermail@example.com"
  ["code"]=>
  string(3) "000"
  ["document"]=>
  string(11) "12345678910"
  ["document_type"]=>
  string(3) "cpf"
  ["type"]=>
  string(10) "individual"
  ["delinquent"]=>
  bool(false)
  ["address"]=>
  object(stdClass)#32 (9) {
    ["id"]=>
    string(21) "addr_xxxxxxxxxxxxxxxxx"
    ["line_1"]=>
    string(40) "001, Example Street, Example Neighbour"
    ["zip_code"]=>
    string(9) "00000-000"
    ["city"]=>
    string(7) "City Name"
    ["state"]=>
    string(2) "SP"
    ["country"]=>
    string(2) "BR"
    ["status"]=>
    string(6) "active"
    ["created_at"]=>
    string(20) "2024-05-15T14:47:37Z"
    ["updated_at"]=>
    string(20) "2024-05-15T14:47:37Z"
  }
  ["created_at"]=>
  string(20) "2024-05-15T14:46:07Z"
  ["updated_at"]=>
  string(20) "2024-05-15T14:47:37Z"
  ["birthdate"]=>
  string(20) "2000-01-01T00:00:00Z"
  ["phones"]=>
  object(stdClass)#27 (1) {
    ["mobile_phone"]=>
    object(stdClass)#18 (3) {
      ["country_code"]=>
      string(2) "55"
      ["number"]=>
      string(9) "911111111"
      ["area_code"]=>
      string(2) "11"
    }
  }
}
```