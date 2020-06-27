- [`/keypair/generate`](#keypairgenerate)
  * [HTTP Method POST](#http-method-post)
    + [Dependencies](#dependencies)
    + [HTTP Response Codes](#http-response-codes)
- [`/keypair`](#keypair)
  * [HTTP Method DELETE](#http-method-delete)
    + [Dependencies](#dependencies-1)
    + [HTTP Response Codes](#http-response-codes-1)
- [`/keypair/private`](#keypairprivate)
  * [HTTP Method GET](#http-method-get)
    + [Dependencies](#dependencies-2)
    + [HTTP Response Codes](#http-response-codes-2)
- [`/keypair/public`](#keypairpublic)
  * [HTTP Method GET](#http-method-get-1)
    + [Dependencies](#dependencies-3)
    + [HTTP Response Codes](#http-response-codes-3)

# `/keypair/generate`

## HTTP Method `POST`

An HTTP request of type `POST` without any payload to `/keypair/generate` instructs ARDENT to generate
an OpenStack keypair.

```bash
~$ curl -i -X POST http://ardent:8080/keypair/generate
```

```bash
~$ http POST http://ardent:8080/keypair/generate
```

## Dependencies

- No keypair is currently being known to ARDENT

# `/keypair`

## HTTP Method `DELETE`

An HTTP request of type `DELETE` without any payload to `/keypair` instructs ARDENT to delete
the OpenStack keypair.

```bash
~$ curl -i -X DELETE http://ardent:8080/keypair
```

```bash
~$ http DELETE http://ardent:8080/keypair
```

## Dependencies

- A keypair is being known to ARDENT

# `/keypair/private`

## HTTP Method `GET`

An HTTP request of type `GET` to `/keypair/private` returns the private key of the OpenStack keypair.

```bash
~$ curl -i -X GET http://ardent:8080/keypair/private
```

```bash
~$ http GET http://ardent:8080/keypair/private
```

## Dependencies

- A keypair has been generated

# `/keypair/public`

## HTTP Method `GET`

An HTTP request of type `GET` to `/keypair/public` returns the private key of the OpenStack keypair.

```bash
~$ curl -i -X GET http://ardent:8080/keypair/public
```

```bash
~$ http GET http://ardent:8080/keypair/public
```

## Dependencies

- A keypair has been generated