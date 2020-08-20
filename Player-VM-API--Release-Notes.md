## Version [2.1.3](https://github.com/cmu-sei/crucible/releases/tag/vm-api-2.1.3)

There are no enhancement details or known issues to report in version 2.1.3.

### Fix Details

Fixed an issue where application did not restart if database was not ready.

## Version [2.1.2](https://github.com/cmu-sei/crucible/releases/tag/vm-api-2.1.2)

>The Player VM API version 2.1.2 requires the Player VM UI version 2.1.2.

### Enhancement Details

- Added real-time updating of VMs.
- Added ability to bulk power on/off VMs.
- Added ability to shut down VMs.

There are no fix details or known issues to report in version 2.1.2.

## Version [2.1.1](https://github.com/cmu-sei/crucible/releases/tag/vm-api-2.1.1)

>The Player VM API version 2.1.1 requires the Player VM UI version 2.1.1.

### Enhancement Details

IP addresses added to vSphere VMs.

### Fix Details

There are no fix details to report in version 2.1.1.

### Known Issues

There are no known issues to report in version 2.1.1.

## Version [2.1.0](https://github.com/cmu-sei/crucible/releases/tag/vm-api-2.1.0)

The Player VM API requires the Player VM UI version 2.1.0 and the Player Console UI version 2.1.0.

### Enhancement Details

>**Breaking Change!** The Console API project is now merged into the VM API. This allows the VM UI to control multiple VMs and provide enhanced features such as controlling power state.  Because of this, the app-settings must be rearranged in order to incorporate the Console API settings into VM API.  Use the new `appsettings.json` file as a guide for the migration.

### Fix Details

There are no fix details to report in version 2.1.0.

### Known Issues

There are no known issues to report in version 2.1.0.

## Version [2.0.0](https://github.com/cmu-sei/crucible/releases/tag/vm-api-2.0.0)

We recommend upgrading all Crucible apps to version 2.0.0. 

### Enhancement Details

Nouns (i.e., terminology) have been updated in all Crucible apps.

### Fix Details

There are no fix details to report in version 2.0.0.

### Known Issues

There are no known issues to report in version 2.0.0.

## Version 1.0.1

### Enhancement Details

There are no enhancements to report in version 1.0.1.

### Fix Details

Fixed error on large ISO uploads. ISO uploads should work as expected up to the `IsoUpload.MaxFileSize` set in `appsettings`.

### Known Issues

There are no known issues to report in version 1.0.1.

## Version 1.0.0

Initial Release.