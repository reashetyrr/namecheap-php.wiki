# The domains namespace
Domains is a namespace in the library, this means that you can fully access everything using: 
```php
$namecheap->domains
```

# Available methods and their return types
The available methods in the domains namespace are: 
* getList: returns an associative array containing the domains matching the filters
* getContacts: returns an associative array containing the contact information related to the contact type (registrant tech admin auxbilling)
* create: return an [[ApiResult]] made from the result of the send creation request
* getTldList: returns an [[ApiResult]] of the TLD list returned by the Namecheap API
* setContacts: returns an [[ApiResult]] made from the result of the send set contacts request
* check: returns an associative array containing the domain information of the domain(s) you passed along
* reactivate: returns an [[ApiResult]] made from the result of the send reactivate request
* renew: returns an [[ApiResult]]made from the result of the send renew request
* getRegistrarLock: returns an associative array containing the registrar lock information
* setRegistrarLock: returns and [[ApiResult]] made from the result of the send setRegistrarLock request
* getInfo: reutrns an associative array containing the information about a domain(s)