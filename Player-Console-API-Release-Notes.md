## Console API deprecated as of June 2020

***The Console API is no longer used*** and should be removed from the environment when migrating to [VM API 2.1.0.](https://github.com/cmu-sei/crucible/wiki/Player-VM-API--Release-Notes) The Console API project has been merged into the [VM API](https://github.com/cmu-sei/crucible/wiki/Player-VM-API--Release-Notes).  

## Version [2.0.0](https://github.com/cmu-sei/crucible/releases/tag/console-api-2.0.0)

We recommend upgrading all Crucible apps to version 2.0.0. 

### Enhancement Details

Nouns (i.e., terminology) have been updated in all Crucible apps.

### Fix Details

There are no fix details to report in version 2.0.0.

### Known Issues

There are no known issues to report in version 2.0.0.

## Version [1.0.4](https://github.com/cmu-sei/crucible/releases/tag/console-api-1.0.4)

> **Breaking change!** `VmOptions.ApiUrl` no longer needs `/vm/api` at the end and must be changed when updating.

### Enhancement Details

- Switched from manually created `HttpClient` to generated `IS3VmApiClient` with `HttpClientFactory` and dependency injection.

### Fix Details

- There are no fix details to report in version 1.0.4.

### Known Issues

- There are no known issues to report in version 1.0.4.

## Version 1.0.2

### Enhancement Details

- No enhancement details to report in version 1.0.2.

### Fix Details

- Requesting a Virtual Machine no longer produces an error if it has unavailable networks.

### Known Issues

- There are no known issues to report in version 1.0.2.

## Version 1.0.0

Initial release.