- [`/stack/create`](#stackcreate)
  * [HTTP Method POST](#http-method-post)
    + [Dependencies](#dependencies)
    + [HTTP Response Codes](#http-response-codes)
      - [200](#200)
      - [202](#202)
      - [403](#403)
      - [500](#500)
- [`/stack/delete`](#stackdelete)
  * [HTTP Method POST](#http-method-post-1)
    + [Dependencies](#dependencies-1)
    + [HTTP Response Codes](#http-response-codes-1)
      - [200](#200-1)
      - [202](#202-1)
      - [403](#403-1)
      - [500](#500-1)
- [`/stack/status/<name>`](#stackstatusname)
  * [HTTP Method GET](#http-method-get)
    + [Dependencies](#dependencies-2)
    + [HTTP Response Codes](#http-response-codes-2)
      - [200](#200-2)
      - [403](#403-2)
  
# `/stack/create`

## HTTP Method `POST`

User (frontend) initiates /stack/create API on ADS interface

```bash
~$ curl -i -X POST -H 'Content-Type:application/json' http://localhost:8080/stack/create -d '{"name":"stackname"}'

```

```bash
~$ http POST http://localhost:8080/stack/create name=vmstack
```

### Dependencies

Only if the following process has been completed successfully, the HEAT stack will be launched:
- HEAT template has been generated successfully via [`POST /hot/generate`](Aʜ#hotdescriptor) method.

### HTTP Response Codes

#### 200

| status_id | status_str |
| --- | --- |
| 221 | Failed to list stacks. \<error msg\> |
| 251 | Failed to locate tenant-openrc |
| 253 | HEAT template is not generated |
| 254 | Empty field(s) found in HEAT template |

#### 202

The stack creation request has been accepted.

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload is expected in the Request |
| 201 | Request is already in progress |
| 201 | Stack delete is in progress |
| 201 | Empty stack name |
| 201 | Stack already exists |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 11 | Failed to decode json received in request body |

# `/stack/delete`

## HTTP Method `POST`

Deleting existing stack identified by the stack's name.

```bash
~$ curl -i -X POST -H 'Content-Type:application/json' http://localhost:8080/stack/delete -d '{"name":"stackname"}'

```

```bash
~$ http POST http://localhost:8080/stack/delete name=vmstack

```

### Dependencies

Only if the following processes have been completed successfully, the HEAT stack will be deleted:
- Admin openrc has been uploaded successfully via [`POST /infra/rc/admin`](Aɪᴘ#infrarcadmin) method. 
- Tenant openrc has been uploaded successfully via [`POST /infra/rc/tenant`](Aɪᴘ#infrarctenant) method.

### HTTP Response Codes

#### 202

The HEAT stack delete request has been accepted.

#### 200

| status_id | status_str |
| --- | --- |
| 221 | Failed to list stacks. \<error msg\> |
| 251 | Failed to locate tenant-openrc |
| 255 | Stack does not exist |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload is expected in the Request |
| 201 | Request is already in progress |
| 201 | Empty stack name |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 11 | Failed to decode json received in request body |

# `/stack/status/<name>`

## HTTP Method `GET`

User (frontend) initiates `/stack/status/<NAME>` API on Aꜱ interface

```bash
~$ curl -i -X GET http://localhost:8080/stack/status/<NAME>

```

```bash
~$ http GET http://localhost:8080/stack/status/<NAME>

```

### Dependencies

Only if the following process has been completed successfully, the HEAT stack status will be returned:
- Tenant openrc has been uploaded successfully via [`POST /infra/rc/tenant`](Aɪᴘ#infrarctenant) method.

### HTTP Response Codes

#### 200

The HEAT stack status has been returned successfully.

| status_id | status_str |
| --- | --- |
| 0 | \<Stack Status\> |
| 0 | Stack create/delete request is in progress |
| 221 | Failed to get stack status |
| 251 | Failed to locate tenant-openrc |
| 255 | Stack does not exist |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload not expected in the Request |
| 201 | Stack does not exist |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 211 | Error in reading stack-create-status/stack-delete-status file |
| 211 | Error in unmarshaling stack-create-status/stack-delete-status file |