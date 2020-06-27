- [High Level Design](#high-level-design)
  * [Component Level Overview](#component-level-overview)
- [Implementation Overview](#implementation-overview)
  * [Code Organization](#code-organization)
    + [cmd](#cmd)
    + [pkg](#pkg)
    + [test](#test)
  * [Response Handling](#response-handling)

# High Level Design
ARDENT application exposes REST based API endpoints that are meant to accomplish different tasks related to orchestration of FLAME platform.

## Component Level Overview

ARDENT application is composed of following components.

**1. Services exposed by ARDENT**

There are four services exposed by ARDENT for achieving different tasks related to FLAME platform orchestration.
* Infra Service
* Sanity-check Service
* HOT Service
* Stack Service

Each of these services provides specific set of functionalities which are exposed by means of interface. These services are initialized by ARDENT application at start-up by calling their respective _NewService()_ function. Call to this function returns handle of the Service. This handle can be used to invoke different functionalities provided by the Service. At the minimum, NewService() function is called with logger and storage interface handle arguments. In addition to these arguments, some services need to invoke functionality provided by other services too. For example: Infra Service needs to invoke specific functionalities of HOT, Stack and Sanity Services. Therefore, when Infra Service is initialized, it is provided with the handles of HOT, Stack and Sanity Services too. An important thing to note here is that currently there does not exist any circular dependency between the existing services. For example, Infra Service need to invoke functionality of HOT, Stack and Sanity Services, but opposite is not true.

All the functions exposed by a Service interface return Status Id and Status Message. Status Id is used to interpret whether Service functionality has resulted into success or failure. Status Message is mainly important to see the error string in case of failure indicated through Status Id.

**2. HTTP Request Handler**

Currently ARDENT uses HTTP based REST APIs for exposing its services. HTTP request handler receives REST APIs from user and then performs following tasks.
* Validates the format of HTTP request.
* If a bad HTTP request is received, then it sends back HTTP Status Code 400.
* Otherwise it routes the request to appropriate handler function based upon the path in the URI. Each handler function further invokes specific functionality of a Service.
* Processes StatusId and StatusMsg returned by Service interface and send back appropriate HTTP Status Code (2XX/4XX/5XX) along with JSON payload. This payload contains the _status_id_ and _status_str_ fields which is effectively the response from Service endpoint. HTTP Status Code and _status_id_ is computed based on the StatusId returned by the Service Interface and Service type itself. On the other hand, _status_str_ field is filled in payload as it is received from Service interface.

On executing ARDENT, HTTP Request Handler is initialized by calling rest package's Handler() function. At init time, in addition to the providing the handle of logger, it is also provided with the handles of all the Services provided by ARDENT. Handler() function initializes gorilla mux router and registers handler function for each service endpoint.

**3. Storage**

ARDENT uses persistent storage for storing infra descriptor uploaded by infra provider. Currently, mysql is being used as the storage back-end. To ADD/DELETE/GET anything to/from storage, ARDENT has defined the Storage Interface functions. In the current implementation, mysql storage module implements these interface functions.

In future, if storage back-end needs to be moved from mysql to any other storage back-end, then the storage interface functions will have to be implemented by new storage module.

ARDENT initializes Storage component at start-up. mysql storage module exports NewStorage() function for its initialization. This function is provided with the logger handle, mysql-server IP, DB Name, DB username and DB password. At the initialization, it tries to connect with the DB and if it fails, then ARDENT application exits.

**4. OpenStack CLI Wrapper**

ARDENT Services, especially Stack Service, need to talk to OpenStack VIM for various orchestration related tasks. This component of ARDENT can be perceived as a library which provides the functional interface to interact with OpenStack. Internally, functions exported by this component execute specific commands provided by openstack python command-line client in a bash. At the minimum, each function is provided with appropriate openrc file which it uses to source in bash before running openstack commands. Each of these functions returns response received from OpenStack in a map (a GO data structure - equivalent to dictionary in python).

ARDENT initializes this orchestration library at start-up. This module exports Initialize() function for its initialization. This function is provided with the logger handle.


# Implementation Overview

## Code Organization

ARDENT repository contains following directories.

    cli/       cmd/       go.mod     go.sum     heat/      pkg/      test/      util/

_cmd_ and _pkg_ folders are of main significance from the perspective of the ARDENT application source code. In addition to these folders, _test_ folder contains integration tests and related code.

_go.mod_ and _go.sum_ are files pertaining to GO module feature. _go.sum_ need not to be changed manually. However, _go.mod_ can be updated with a new package, if this package is required from a specific version, otherwise any new package imported in any .go source file will have its entry added in go.mod file from latest version.

Here is the brief description of what _cmd_, _pkg_ and _test_ directories contain.

### cmd

This folder further contains a folder named _ardent_. This folder represents the package _main_, which effectively is the entry point of the ARDENT application.

Only file in this package is the _main.go_ and this files itself contains only one function that is _main()_. This is the first function invoked on running ARDENT binary. So, this function is responsible for parsing and validating command line parameters, initializing logger, storage and the Services exposed by ARDENT. In addition to these, it also starts HTTP server.

### pkg

This folder contains source code for different GO packages used by ARDENT application.

* Core implementation of ARDENT Services is present in different packages inside **domain** folder. It further contains different packages.
  * Packages for the Services are present in their respective folders named as **infra**, **sanity**, **hot** and **stack**. Each service specific folder contains **service.go** file. This file contains **Service** interface and definitions of the functions provided by it.
  * Apart from the Service specific folders, **util** folder is containing few utility functions which are being called by different packages.
  * Another folder named as **models** is containing the data structures which are shared between packages. For example, DB tables related structures that are used to pass infra related information from infra service to storage interface implementation, are defined in the models package.
* Currently, ARDENT is a REST based application, so all the REST request handling code is present in **http/rest** folder. Later, if there is a requirement to expose ARDENT's APIs using another protocol such as gRPC, then a new implementation can go in http/grpc folder and main package can be modified to initialize gRPC specific interface rather than REST interface.
* Storage interface is currently implemented in **storage/mysql** folder. This folder has a file named repository.go which contains all the functionality required to interact with mysql DB. This is the file which contains implementation of **Repository** interface that is defined in **models/infra.go**. This interface contains **Add()**, **Remove()** and **Get()** functions only. As evident from their names itself, these interface functions are meant to add, delete and retrieve records from a storage. Update() function is currently not added in this interface.
If another storage back-end is required in future, then Repository interface needs to be implemented. Code for this storage back-end can go in storage/mongodb folder, if MongoDB is chosen as the new storage back-end. Its implementation will have to provide implementation for Add(), Remove() and Get() functions. In addition to this, main.go will initialize the new storage back-end's instead of mysql back-end.

* Orchestrator package is used by ARDENT to communicate with OpenStack. This package exports different functions for performing various operations such as creating/deleting a flavor, creating/deleting HEAT stack, on OpenStack platform. These functions take Openrc as the argument and return OpenStack command output as JSON. Internally, the exported functions uses bash to invoke python-openstackclient commands. ARDENT Services calls these functions by passing appropriate openrc file (tenant or admin) and decodes the JSON output returned by them.

### test

_integration_ folder inside _test_ folder contains _infra_descriptor_to_storage_test.go_ file and three directories named as _testcases_, _testresults_ and _testdata_.

* _testcases_ contains different JSON files containing multiple test cases.
* _testresults_ contains few yaml files where each one of them corresponds to a specific test case. Each file contains expected HEAT template generated by a specific test case.
* _testdata_ contains infra descriptor files that are used as input to some test cases.
* _infra_descriptor_to_storage_test.go_ contains source code for running different test cases mentioned in _testcases_ folder. It also matches output HOT with their expected HOT in _testresults_, for hot service related test cases. 

## Response Handling

HTTP REST handler calls interface functions of different Services. As mentioned above, _StatusId_ and _StatusMsg_ are returned by interface function of each Service. StatusId and StatusMsg types are defined in **errors.go** file of **models** package. Apart from StatusId and StatusMsg, this file also defines some common error codes, different ranges of common error codes and Service specific error ranges. An example of common error code is EXTERNAL_ORCH_ERR which is returned whenever there's an error from orchestrator where as service specific error code ranges are used to distinguish errors from different services.

Each Service also possesses an **error.go** file that defines Service specific errors e.g. _STACK_SERVICE_TENANT_RC_NOT_UPLOADED_ERR_ which is returned by stack service endpoint when tenant-openrc is required but not uploaded.

However, final _HTTP status code_ and _status_id_ (returned in JSON payload of an HTTP response) is interpreted on the basis of StatusId returned by a Service function. HTTP status code is computed on the basis of StatusId whereas status_id in the JSON payload is computed on the basis of both StatusId and Service type (i.e. which service has returned this StatusId). _getStatusCode()_ function defined in _handler.go_ of _rest_ package is responsible for computing the HTTP status code and status_id. Additionally, _status_str_ field is filled in payload as it is received from Service interface.

## Code Documentation

The familiar go command-line tool, which is used to go run or go build or go test, also has a subcommand _doc_.
The _doc_ subcommand prints out the documentation for whatever argument is passed to it: a package, const, func, type, var, or method.

To view documentation of a particular package, run following command:

```
go doc -all <path to package>
```

e.g. To document package _rest_, run the following command:

```
go doc -all pkg/http/rest
```

Above command will document all types of exported fields(const, func, type, var and methods) which exist in _rest_ package.

To view exported as well as unexported fields for a particular package, run the following command:

```
go doc -all -u <path to package>
```

Note: go doc generates documentation only for a package containing GO files. It does not document a package nesting other packages or GO file(s).