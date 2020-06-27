- [`/infra/descriptor`](#infradescriptor)
  * [HTTP Method `PUT`](#http-method-put)
    + [Dependencies](#dependencies)
    + [HTTP Response Codes](#http-response-codes)
      - [200](#200)
      - [403](#403)
      - [500](#500)
  * [HTTP Method `DELETE`](#http-method-delete)
    + [Dependencies](#dependencies-1)
    + [HTTP Response Codes](#http-response-codes-1)
      - [200](#200-1)
      - [403](#403-1)
      - [500](#500-2)
- [`/infra/rc/admin`](#infrarcadmin)
  * [HTTP Method `PUT`](#http-method-put-1)
    + [Dependencies](#dependencies-2)
    + [HTTP Response Codes](#http-response-codes-2)
      - [200](#200-2)
      - [403](#403-2)
      - [500](#500-2)
  * [HTTP Method `DELETE`](#http-method-delete-1)
    + [Dependencies](#dependencies-3)
    + [HTTP Response Codes](#http-response-codes-3)
      - [200](#200-3)
      - [403](#403-3)
      - [500](#500-3)
- [`/infra/rc/tenant`](#infrarctenant)
  * [HTTP Method `PUT`](#http-method-put-2)
    + [Dependencies](#dependencies-4)
    + [HTTP Response Codes](#http-response-codes-4)
      - [200](#200-4)
      - [403](#403-4)
      - [500](#500-4)
  * [HTTP Method `DELETE`](#http-method-delete-2)
    + [Dependencies](#dependencies-5)
    + [HTTP Response Codes](#http-response-codes-5)
      - [200](#200-5)
      - [403](#403-5)
      - [500](#500-5)

# `/infra/descriptor`

## HTTP Method `PUT`

This resource allows infrastructure providers to upload/update their infrastructure descriptor to ARDENT. Only if no other request is in progress, the request is accepted.

```bash
~$ curl -i -X PUT --data-binary '@infra-descriptor.yml' http://ardent:8080/infra/descriptor
```

```bash
~$ http PUT http://ardent:8080/infra/descriptor @infra-descriptor-ide.yml
```

### Dependencies

none

### HTTP Response Codes

#### 200

The infrastructure descriptor has been accepted and parsed successfully.

| status_id | status_str |
| --- | --- |
| 0 | Request Successful |
| 151 | Failed to locate tenant-openrc |
| 152 | Failed to unmarshal infra descriptor |
| 121 | Failed to list Stack |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload expected in the Request |
| 101 | Request is already in progress |
| 101 | HEAT stack is launched |
| 101 | Failed to remove sanity-result file |
| 101 | Failed to remove stack-create-status/stack-delete-status file |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 11 | Failed to read bytes from infra-descriptor file |
| 111 | Failed to write Temp Admin Openrc file |
| 111 | Failed to remove HEAT template file |
| 112 | Failed to add descriptor to DB |
| 112 | Failed to delete cluster flavors from DB |
| 112 | Failed to delete Compute Nodes from Storage |

## HTTP Method `DELETE`

This resource allows infrastructure providers to remove Infrastructure Descriptor. The Delete request is accepted only if tenant openrc is present and stack is not launched.

```bash
~$ curl -i -X DELETE http://localhost:8080/infra/descriptor
```

```bash
~$ http DELETE http://localhost:8080/infra/descriptor
```

### Dependencies

Only if the following processes have been completed successfully, the Infra Descriptor will be deleted:
- The tenant openrc has been uploaded and processed successfully via [`PUT /infra/rc/tenant`](Aɪᴘ#infrarctenant) method.
- Stack is deleted via [`POST /stack/delete`](ADS#stackdelete) method.


### HTTP Response Codes

#### 200

The infrastructure descriptor has been accepted and parsed successfully.

| status_id | status_str |
| --- | --- |
| 0 | Request Successful|
| 151 | Failed to locate tenant-openrc |
| 121 | Failed to list Stack |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload not expected in the Request |
| 101 | Request is already in progress |
| 101 | HEAT stack is launched |
| 101 | Failed to remove sanity-result file |
| 101 | Failed to remove stack-create-status/stack-delete-status file |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 111 | Failed to remove HEAT template file |
| 112 | Failed to delete cluster flavors from DB |
| 112 | Failed to delete Compute Nodes from Storage |

# `/infra/rc/admin`

## HTTP Method `PUT`

This resource allows infrastructure providers to upload/update Admin Openrc. Only if no other request is in progress, the request is accepted.

```bash
~$ curl -i -X PUT --data-binary '@admin-openrc' http://localhost:8080/infra/rc/admin
```

```bash
~$ http PUT http://localhost:8080/infra/rc/admin @admin-openrc
```

### Dependencies

none

### HTTP Response Codes

#### 200

The Admin OpenRC has been uploaded successfully.

| status_id | status_str |
| --- | --- |
| 0 | Request Successful |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload expected in the Request |
| 101 | Request is already in progress |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 11 | Failed to read bytes from admin-openrc file |
| 111 | Failed to write Temp Admin Openrc file |

## HTTP Method `DELETE`

This resource allows infrastructure providers to delete Admin OpenRC.

```bash
~$ curl -i -X DELETE http://localhost:8080/infra/rc/admin
```

```bash
~$ http DELETE http://localhost:8080/infra/rc/admin
```

### Dependencies

Only if the following process has been completed successfully, the Admin OpenRC will be deleted:
- The Admin OpenRC has been uploaded successfully via [`PUT /infra/rc/admin`](Aɪᴘ#infrarcadmin) method.

### HTTP Response Codes

#### 200

| status_id | status_str |
| --- | --- |
| 0 | Request Successful |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload not expected in the Request |
| 101 | Failed to locate admin-openrc file |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 111 | Failed to remove admin-openrc file |


# `/infra/rc/tenant`

## HTTP Method `PUT`

This resource allows infrastructure providers to upload/update Tenant Openrc. Only if no other request is in progress, the request is accepted.

```bash
~$ curl -i -X PUT --data-binary '@tenant-openrc' http://localhost:8080/infra/rc/tenant
```

```bash
~$ http PUT http://localhost:8080/infra/rc/tenant @tenant-openrc
```

### Dependencies

none

### HTTP Response Codes

#### 200

The Tenant OpenRC has been uploaded successfully.

| status_id | status_str |
| --- | --- |
| 0 | Request Successful |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload expected in the Request |
| 101 | Request is already in progress |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 11 | Failed to read bytes from tenant-openrc file |
| 111 | Failed to write Temp Tenant Openrc file |

## HTTP Method `DELETE`

This resource allows infrastructure providers to delete Tenant OpenRC.

```bash
~$ curl -i -X DELETE http://localhost:8080/infra/rc/tenant
```

```bash
~$ http DELETE http://localhost:8080/infra/rc/tenant
```

### Dependencies

Only if the following process has been completed successfully, the Tenant OpenRC will be deleted:
- The Tenant OpenRC has been uploaded successfully via [`PUT /infra/rc/tenant`](Aɪᴘ#infrarctenant) method.

### HTTP Response Codes

#### 200

The Tenant OpenRC has been deleted successfully.

| status_id | status_str |
| --- | --- |
| 0 | Request Successful |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload not expected in the Request |
| 101 | Failed to locate tenant-openrc file |


#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 111 | Failed to remove tenant-openrc file |