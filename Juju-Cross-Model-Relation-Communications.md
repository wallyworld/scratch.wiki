# Charm Store

## REST Resources

### Services

	/services
	/services/:service
	/services/u/:user/:service

### Service ACL

	/services/:service/perm/:perm

## Services API

### Media Types

Value | Description 
-----|------------
application/vnd+juju.serviceoffer+json; version=1 | Metadata used to describe a service offer.
application/vnd+juju.serviceofferacl+json; version=1 | The ACLs for a service offer.

#### Definitions

juju.serviceoffer; version 1
```json
{
    "user": string
    "name": string
    "description": string
    "display_name": string
    "api_endpoints": [ip_address(string), ...]
    "grant-read": [user(string), ...] 
    "charm": string
    "endpoints": [
        {
            "name": string
            "interface": string
            "role": string
            "optional": bool
            "limit": int
        },...
    ]
}
```
juju.serviceofferacls; version 1
```json
{
    "read": [string, ...]
    "write": [string, ...]
}
```


### Links

Name | Description 
-----|------------
acls | The ACL resource for a given service offer.

### Publish Service Offer
    [POST] /services

This API is used to publish a service offer to the charm store.

#### Parameters

Name | Type | Description
-----|------|--------------
None||

#### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.

#### Input (request JSON body)

Name | Type | Description
-----|------|--------------
` `|`juju.serviceoffer` | The service offer metadata.

##### Example
```json
{
    "user": "ibm"
    "name": "hosted-db2
    "description": "An enterprise database"
    "display_name": "db2"
    "api_endpoints": ["192.1.2.3"]
    "grant-read": ["public"] 
    "charm": "db2"
    "endpoints": [
        {
            "name": "database"
            "interface": "db2"
            "role": "provides"
            "optional": false
            "limit": 0
        }
    ]
}
```

#### Response

    Status: 201 Created
	Location: {service_offer_url}
	Link: {service_acls_url}; rel="acls"

### Update Service Offer
    [PUT] /services/:service
    [PUT] /services/u/:user/:service    

This API is used to update a service offer in the charm store.
For simplicity, we will replace the offering in its entirety.

#### Parameters

Name | Type | Description
-----|------|--------------
service|string|The name of the service to replace.
user|string|The user who owns the service to replace.

#### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.

#### Input (request JSON body)

Name | Type | Description
-----|------|--------------
` `|`juju.serviceoffer` | The service offer metadata.

##### Example
```json
{
    "user": "ibm"
    "name": "hosted-db2
    "description": "An enterprise database"
    "display_name": "db2"
    "api_endpoints": ["192.1.2.3"]
    "grant-read": ["public"] 
    "charm": "db2"
    "endpoints": [
        {
            "name": "database"
            "interface": "db2"
            "role": "provides"
            "optional": false
            "limit": 0
        }
    ]
}
```

#### Response

    Status: 200 OK
	Link: {service_acls_url}; rel="acls"

### Query Service Offers
Query a particular service:

    [GET] /services/:service
    [GET] /services/u/:user/:service    

Query services based on criteria:

    [GET] /services
    [GET] /services?:param={value}&...

This API is used to find the service offer metadata for selected service(s).

#### Parameters

Name | Type | Description
-----|------|--------------
service|string|The name of the service.
user|string|The user who owns the service.
display_name|string|The display name of a service.
endpoint_name|string|The name of an endpoint.
endpoint_interface|string|The interface of an endpoint.

#### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.
`Accepts`|string| Supports: application/vnd+juju.serviceoffer+json

#### Input (request JSON body)

Name | Type | Description
-----|------|--------------
||

#### Response

    Status: 200 OK

Example
```json
{
    "links": {
	  "self": "https://192.1.2.3/services/hosted-db2"
	  "acls": "https://192.1.2.3/services/hosted-db2/perms/123"	
	}
    "user": "ibm"
    "name": "hosted-db2
    "description": "An enterprise database"
    "display_name": "db2"
    "api_endpoints": ["192.1.2.3"]
    "grant-read": ["public"] 
    "charm": "db2"
    "endpoints": [
        {
            "name": "database"
            "interface": "db2"
            "role": "provides"
            "optional": false
            "limit": 0
        }
    ]
}
```


### Set Service Offer ACL

    [PUT] /services/:service/perm/:perm
    [PUT] /services/u/:user/:service/perm/:perm    

This API is used to update the ACLs for a service.
For simplicity, we will replace the acl value in its entirety.

> The actual URL should come from querying the service metadata for the service we want to update.

#### Parameters

Name | Type | Description
-----|------|--------------
service|string|The name of the service to replace.
user|string|The user who owns the service to replace.

#### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.

#### Input (request JSON body)

Name | Type | Description
-----|------|--------------
` `|`juju.serviceofferacl` | The service offer acl values.

##### Example
```json
{
    "read": ["public", "ibm"]
    "write": ["ibm"]
}
```

#### Response

    Status: 200 OK


# Juju 

## REST Resources

### Services

	/services
	/services/:service

### Relations

	/services/:service/relations
	/services/:service/relation/:relation


## Services API

#### Media Types

Value | Description 
-----|------------
application/vnd+juju.relationsettings+json; version=1 | Settings for all units on one side of a relation.
application/vnd+juju.endpointrequest+json; version=1 | Endpoint metadata describing the consumer endpoints and desired matching vendor endpoint names.


##### Type Definitions

juju.relationsettings version=1
```json
{
  "unit_settings" : {
    unit-tag(string): {
	  key(string): object
    } 
  }
}
```
juju.endpointrequest version=1
```json
{
  "consumer_endpoints" : [endpoint, ...]
  "vendor_endpoints" : [string, ...]  
}
```

#### Links

Name | Description 
-----|------------
relation_settings | The settings for all units on the local side of the relation.
remote_relation_settings | The settings for all units on the remote side of the relation.
remote_relation_settings_poll | Accepts a GET to return when settings different to those at the time the link was created are available.

### Add Relation
    [POST] /services/:service

#### Parameters

Name | Type | Description
-----|------|--------------
`service`|`string` | The name of the service offering.

#### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.
`Accept`|`string`| .

#### Input (request JSON body)

Name | Type | Description
-----|------|--------------
`consumer_endpoints`|`endpoint list` | The endpoints for the consuming service.
`vendor_endpoints` | string list | The endpoint names to which we wish to join the consumer endpoints.

##### Endpoint Type
Name | Type | Description
-----|------|--------------
name | string | the name of the endpoint
interface | string | the interface of the endpoint
role | string | the role of the endpoint (provides, requires)

##### Example
```json
{
  "consumer_endpoints": [
    {
      "name": "db",
      "interface": "db2",
      "role": "requires",
    }
  ],
  "vendor_endpoints": ["hostdb2"]
}
```

#### Response

    Status: 201 Created
	Location: {service_relation_url}
	Link: {remote_relation_settings_url}; rel="settings",
    Link: {remote_relation_settings_longpoll_url}; rel="settings_poll" 
    
##### Example
```json
{
  "unit_settings" : {
    "unit-foo=0": {
	  "password": "secret"
	  "port": 1234
    } 
  }
}
```

Only active units are included in the response. Any departed units are not included and thus the presence of such units on the calling side is an indication that the those units should be removed from the relation.

	Status: 401 Unauthorized
	Status: 403 Forbidden
	Status: TODO ... complete

### Read Relation Settings
    [GET] {remote_relation_settings_url}
    [GET] {remote_relation_settings_longpoll_url}

The longpoll URL blocks until new settings are available, different to those at the time the link was created.

#### Parameters

Name | Type | Description
-----|------|--------------
None| |

#### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.
`Accept`|`string`| Supports: application/vnd+juju.relationsettings+json

#### Input (request JSON body)

Name | Type | Description
-----|------|--------------
None | |

#### Response

    Status: 200 Success
##### Example
```json
{
  "unit_settings" : {
    "unit-foo=0": {
	  "password": "secret"
	  "port": 1234
    } 
  }
}
```
Only active units are included in the response. Any departed units are not included and thus the presence of such units on the calling side is an indication that the those units should be removed from the relation.

	Status: 401 Unauthorized
	Status: 403 Forbidden
	Status: TODO ... complete

### Update Relation Settings
    [PUT] {relation_settings_url}

#### Parameters

Name | Type | Description
-----|------|--------------
None| |

#### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.

#### Input (request JSON body)

juju.relationsettings
```json
{
  "unit_settings" : {
    "{unit-tag}": {
	  "{key}": "{value}"
    } 
  }
}
```

#### Response

    Status: 200 Success
	Status: 401 Unauthorized
	Status: 403 Forbidden
	Status: TODO ... complete
