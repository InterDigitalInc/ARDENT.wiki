- [`/sanity-check`](#sanity-check)
  * [HTTP Method POST](#http-method-post)
    + [Dependencies](#dependencies)
    + [HTTP Response Codes](#http-response-codes)
      - [202](#202)
      - [403](#403)
      - [500](#500)
- [`/sanity-check/status`](#sanity-checkstatus)
  * [HTTP Method GET](#http-method-get)
    + [Dependencies](#dependencies-1)
    + [HTTP Response Codes](#http-response-codes-1)
      - [200](#200)
      - [403](#403-1)
      - [500](#500-1)
- [`/sanity-check/results`](#sanityresults)
  * [HTTP Method GET](#http-method-get-1)
    + [Dependencies](#dependencies-2)
    + [HTTP Response Codes](#http-response-codes-2)
      - [200](#200-1)
      - [403](#403-2)
      - [500](#500-2)

# `/sanity-check`

## HTTP Method `POST`

This resource requests ARDENT to initiate Sanity-Check process. Only if no other Sanity-Check request is in progress, the request is accepted.

```bash
~$ curl -i -X POST http://localhost:8080/sanity-check
```

```bash
~$ http POST http://localhost:8080/sanity-check
```

### Dependencies

Only if the following processes have been completed successfully, the Sanity-Check process will be initiated:
- The infrastructure descriptor has been uploaded and processed successfully via [`POST /infra/descriptor`](Aɪᴘ#infradescriptor) method.
- The tenant openrc has been uploaded and processed successfully via [`POST /infra/rc/tenant`](Aɪᴘ#infrarctenant) method.


### HTTP Response Codes

#### 202

The Sanity-Check request has been accepted and Sanity process has started successfully.

No payload

```
```

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload not expected in the Request|
| 401 | Request is already in progress |
| 401 | Incomplete infra descriptor found: compute-nodes are not present |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 411 | Infra Context not initialised properly |
| 412 | Failed to retrieve computes from storage |

# `/sanity-check/status`

## HTTP Method `GET`

This resource requests ARDENT to return status of Sanity-Check process.

```bash
~$ curl -i -X GET http://localhost:8080/sanity-check/status
```

```bash
~$ http GET http://localhost:8080/sanity-check/status
```

### Dependencies

Only if the following process has been completed successfully, the Sanity-Check process status will be returned:
- The Sanity-Check has been initiated successfully via [`POST /sanity-check`](#http-method-post) method.


### HTTP Response Codes

#### 200

The Sanity-Check process status has been returned successfully.

| status_id | status_str |
| --- | --- |
| 0 | Sanity-Check Status |
| 452 | Sanity-Check failed |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload not expected in the Request |
| 401 | Sanity-Check not initiated |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 411 | Error in reading sanity result file |

# `/sanity-check/results`

## HTTP Method `GET`

This resource requests ARDENT to return Sanity-Check result.

```bash
~$ curl -i -X GET http://localhost:8080/sanity-check/results
```

```bash
~$ http GET http://localhost:8080/sanity-check/results
```

### Dependencies

Only if the following process has been completed successfully, the Sanity-Check result will be returned:
- The Sanity-Check has been initiated successfully via [`POST /sanity-check`](#http-method-post) method.


### HTTP Response Codes

#### 200

The Sanity-Check process status has been returned successfully.

| status_id | status_str |
| --- | --- |
| 0 | Sanity-Check Result |

#### 403

A 403 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 1 | Payload not expected in the Request |
| 401 | Sanity-Check is in progress |
| 401 | Sanity-Check not initiated |

#### 500

A 500 HTTP response always carries a json-encoded payload with a unique status ID and a human
readable string describing the error.

| status_id | status_str |
| --- | --- |
| 411 | Error in reading sanity result file |