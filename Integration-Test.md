## Integration Test

**Integration test folder path** - `ardent/test/integration`

`integration` folder consists of a Go test file `infra_descriptor_to_storage_test.go` and folders `testcases`, `testdata` and `testresults`.

`testcases` folder contains JSON files having all possible scenarios to be tested for respective endpoints. `testdata` folder contains set of data e.g. infra-descriptor.yml, required to test those test cases and `testresults` folder contains HEAT templates to compare with the generated ones.

## Test Cases

Following are the JSON files present in `testcases` folder:

#### infraDescriptor.json

This file contains all the cases to test API `/infra/descriptor` for method POST, PUT and DELETE.
Input files `infra-descriptor.yml` and `infra-descriptor-modified.yml` present in `testdata` folder are used to test method POST and PUT respectively.

#### infraToStorage.json

This file contains test scenarios to test infrastructure provider to storage leg.
Input files prefixed with invalid and empty present in `testdata` folder are used to test error cases while `infra-descriptor.yml` is used to test the successful scenario.

#### openRC.json

This file contains test cases to test APIs `/infra/rc/admin` and `/infra/rc/tenant` for method POST, PUT and DELETE.
Input OpenRC files to test POST and PUT methods for these two APIs are present in `testdata` folder and have suffix “initial” and “final” respectively. These OpenRC files must be replaced with the actual files being used in the current OpenStack setup.

#### sanityCheck.json

This file contains test cases to test `/sanity-check` endpoint APIs.
Input infra descriptor files to generate warnings in sanity result are kept in `testdata`. Those files name starts with id-sanity and are suffixed with the respective scenario e.g. `id-sanity-missing-network.yml`. Sanity result files for such cases get generated in `integration` folder with the same suffix e.g. `sanity-result-Missing-Network`.

#### storageToHeatTemplate.json

This file contains test cases to test `/hot/generate` API for method POST and `/hot/descriptor` API for method GET and DELETE. In order to test successful generation of HEAT template, sanity result must be warning free. So, the input file 'id-sanity.yml' present in 'testdata' which is used for this test case must have actual Names and IDs for Networks, Subnets, and Security-Groups of the OpenStack setup being used.
HEAT templates present in `testresults` are compared with the generated ones. In case any of the test cases fails, expected and actual prefixed files containing map get generated in `integration` folder for the respective test case. On comparing those files, if only network-lan positions for SRpoa type nodes are interchanged, failure can be ignored.

```
Note: To run integration test with a new setup without any failure, input YAML files with the name or prefix
id-sanity and heat-descriptor present in folder testdata must be updated with the IDs of networks, subnets
and security-groups created in the current OpenStack setup.

Also, HEAT templates present in the folder testresults must also be the generated ones with input files containing
Ids of the current setup. Refer storageToHeatTemplate.json present in folder testcases to see which input file is
required to be modified for which HEAT template and do the changes accordingly. 
```
  
## Execution

Following are the steps to execute the integration test:

1. Go to integration folder (ardent/test/integration)

```bash
~/$ cd ardent/test/integration
```
2. Execute the following command to run integration test:

```bash
~/$ CGO_ENABLED=0 go test ./... -v -cover -mysqlusr=<user-name> -mysqlpwd=<password> -mysqlserverip=<mysql-server-ip> -dbname=<database-name>
```
Where "mysqlusr", "mysqlpwd", "mysqlserverip" and "dbname" are mandatory flags.