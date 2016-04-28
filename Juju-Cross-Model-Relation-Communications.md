# Resources

## Services

	/services
	/services/:service

## Relations

	/services/:service/relations
	/services/:service/:relation


# Services API

### Media Types

Value | Description 
-----|------------
application/vnd+juju.relationsettings+json; version=1 | Settings for all units on one side of a relation.

#### Definitions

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

### Links

Name | Description 
-----|------------
relation_settings | The settings for all units on the local side of the relation.
remote_relation_settings | The settings for all units on the remote side of the relation.
remote_relation_settings_poll | Accepts a GET to return when settings different to those at the time the link was created are available.

## Add Relation
    [POST] /services/:service

### Parameters

Name | Type | Description
-----|------|--------------
`service`|`string` | The name of the service offering.

### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.
`Accept`|`string`| Response content type.

### Input (request JSON body)

Name | Type | Description
-----|------|--------------
`consumer_endpoints`|`endpoint list` | The endpoints for the consuming service.
`vendor_endpoints` | string list | The endpoint names to which we wish to join the consumer endpoints.

#### Endpoint Type
Name | Type | Description
-----|------|--------------
name | string | the name of the endpoint
interface | string | the interface of the endpoint
role | string | the role of the endpoint (provides, requires)

#### Example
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

### Response

    Status: 201 Created
	Location: {service_relation_url}
	Link: {remote_relation_settings_url}; rel="settings",
    Link: {remote_relation_settings_longpoll_url}; rel="settings_poll" 
    
#### Example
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

## Read Relation Settings
    [GET] {remote_relation_settings_url}
    [GET] {remote_relation_settings_longpoll_url}

The longpoll URL blocks until new settings are available, different to those at the time the link was created.

### Parameters

Name | Type | Description
-----|------|--------------
None| |

### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.
`Accept`|`string`| Response content type.

### Input (request JSON body)

Name | Type | Description
-----|------|--------------
None | |

### Response

    Status: 200 Success
#### Example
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

## Update Relation Settings
    [PUT] {relation_settings_url}

### Parameters

Name | Type | Description
-----|------|--------------
None| |

### Headers

Name | Type | Description
-----|------|--------------
`Authorization`|`string` | OAuth2 token.

### Input (request JSON body)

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

### Response

    Status: 200 Success
	Status: 401 Unauthorized
	Status: 403 Forbidden
	Status: TODO ... complete
