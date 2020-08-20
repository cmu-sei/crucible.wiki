## Version [2.1.0](https://github.com/cmu-sei/crucible/tree/caster-api-2.1.0)

>Caster API 2.1.0 **requires** Caster UI 2.1.0.

### Enhancement Details

Support for selecting Terraform version has been added.

### Fix Details

Fixed an issue where the application did not restart if database was not ready.

### Known Issues

There are no known issues to report in version 2.1.0.

## Version [2.0.3](https://github.com/cmu-sei/crucible/tree/caster-api-2.0.3)

There are no enhancement details or known issues to report in version 2.0.3.

### Fix Details

An error that was misleading that occurred when using the Crucible Terraform provider with an empty Terraform configuration has been fixed.

## Version [2.0.2](https://github.com/cmu-sei/crucible/tree/caster-api-2.0.2)

### Enhancement Details

Added flag for Terraform `redirectStandardError` in order to correctly parse Terraform when in Debug mode.

### Fix Details

There are no fix details to report in version 2.0.2.

### Known Issues

There are no known issues to report in version 2.0.2.

## Version [2.0.1](https://github.com/cmu-sei/crucible/tree/caster-api-2.0.1)

### Enhancement Details

There are no enhancement details to report in version 2.0.1.

### Fix Details

Issue fixed to avoid deleting a VM from Player if no `team_id` variable is specified.

### Known Issues

There are no known issues to report in version 2.0.1.

## Version [2.0.0](https://github.com/cmu-sei/crucible/tree/caster-api-2.0.0)

We recommend upgrading all Crucible apps to version 2.0.0. 

### Enhancement Details

- Nouns (i.e., terminology) have been updated in all Crucible apps.
- Improved error handling when saving state has been implemented.

### Fix Details

There are no fix details to report in version 2.0.0.

### Known Issues

There are no known issues to report in version 2.0.0.

## Version [1.1.11](https://github.com/cmu-sei/crucible/tree/caster-api-1.1.11)

### Enhancement Details

- Added the ability for System Administrators to prevent workspace operations.  This prevents users from starting workspace actions immediately prior to system maintenance.

### Fix Details

- There are no fix details to report in version 1.1.11. 

### Known Issues

- There are no known issues to report in version 1.1.11.

## Version [1.1.10](https://github.com/cmu-sei/crucible/tree/caster-api-1.1.10)

### Enhancement Details

- Added validation checks for workspace names.
- Added module sorting by release date.
- Included support for adding a `vsphere_virtual_machine` to multiple teams.

### Fix Details

- Fixed issue where dynamic host workspace run failed when string indexed resource was present.

### Known Issues

- There are no known issues to report in version 1.1.10.

## Version [1.1.6](https://github.com/cmu-sei/crucible/tree/caster-api-1.1.6)

### Enhancement Details

- Added the ability to export exercises, directories, and files.
- Added the ability to import exercises, directories, and files.

### Fix Details

- Fixed an issue where having a space in a resource address caused an error.
- Fixed always seeing 0 machines added when parsing plan output.

### Known Issues

There are no known issues to report in version 1.1.6.

## Version 1.1.4

### Enhancement Details

**SignalR Implementation** - SignalR has been added to Caster via the `/hubs` endpoint.  In order to support this, the environment's reverse proxy must properly route the websocket traffic (similar to `/notifications` in Player).

Real-time streaming of Run output.

Deleting or renaming a File will implicitly attempt to lock the File first, rather than throwing an error if not locked.

Added a `SelectAll` property to **Taint/Untaint** to perform an action on all Resources in the Workspace.

### Fix Details

Fixed errors when parsing some Terraform Modules.

Fixed tainting Resources created from a Module and Resources in a non-Default Workspace.

`CreateSnippet` now only adds quotes to variable values of type string, rather than all variables.

### Known Issues
There are no known issues to report in version 1.1.4.

## Version 1.1.2

### Enhancement Details 

Upgraded to **.NET Core 3.1**:
-   Switched all JSON serialization to System.Text.Json.
-   Updated API documentation to OpenAPI 3.0.

Added **File Locking**:
- A file must be locked before it can be edited.
- Only one User can hold the lock on a File at a time.

Added **Administrative File Locking**:
- An Administrator can administratively lock a File such that only other Administrators can edit or delete it.

Added **File Versioning**:
- Whenever a File's content is saved, a new version is created.
- File Versions can be tagged for permanent storage.
- Deleted Files are not removed from the database. `IsDeleted` is set to `true` and File will not be returned from queries unless deleted Files are requested.
- **Untagged versions** are deleted in the following manner:
  - After one week, ***only*** keep the last save for each day.
  - After one month, delete ***all*** untagged.

**Added SignalR** broadcasts for some operations:
- Update and Deletes for Files/Workspaces/Directories are now broadcast to connected clients.
- Broadcasts are grouped by `ExerciseId`, so only updates relevant to the Exercise currently open are sent to the client.

### Fix Details 
Made `GitlabGroupId` nullable so app does not error on start with default settings.
Marked **Type** as Required on Resource GET.
### Known Issues
There are no known issues to report in version 1.1.2.

## Version 1.1.1

### Enhancement Details 
Added endpoints to **Taint/Untaint Resources** and to **Refresh Resources** in a Workspace.

Added `SearchableAttributes` and `AdditionalAttributes` to Resource responses:
- **SearchableAttributes** are always returned and consist of type-specific attributes that may be relevant for searching (IP addresses for virtual machines, vlan_id for networks, etc.).
- **AdditionalAttributes** are only returned if requested and is a complete json dump of all attributes for a Resource from the Terraform state.

Added limit to Runs Query.
### Fix Details 
There are no fix details to report in version 1.1.1.

### Known Issues
There are no known issues to report in version 1.1.1.

## Version 1.1.0

### Enhancement Details 
Added **Directory hierarchies** and removed Shared property on Directory:
- Added ability for Directories to contain sub-Directories, forming a hierarchy. Files are merged together from all parent directories, removing the need for the previous Shared property functionality.
- *Any previous Exercises that relied on the Shared property on Directory will need to be updated or it will **not work** as expected.* 
- Setting the previously Shared Directory as the parent of the rest of the Directories should replicate the same functionality in most cases. This can currently only be done through an API call by changing the `ParentId` of the affected Directories.

Added **Permissions:**
- Currently two Permissions can be given to a User:
  - **System Admin** - has full rights and can do anything in Caster
  - **Content Developer** - Can perform all non-administrative actions including Create/Edit/Delete an Exercise/Directory/Workspace/File.
- **Authenticated users** without any permissions can perform no actions and retrieve no information.
- Users can be preadded by adding them to the SeedData's Users section of the settings file and Permissions can be seeded through the UserPermissions subsection.
  - At least one System Admin must be specified or no one will have access to the API.
  - If no users are preseeded, then the first user to make an API call will be given the System Admin permission.
  - Subsequent Users can be given permissions by the initial System Admin(s).

Added support for **Terraform** modules from GitLab.

Added **DynamicHost** property to Workspace:
- Hosts can be added to an Exercise that are dynamically selected for a Run based on number of virtual machines deployed to them.

Added optional query parameters to retrieve Plan and/or Apply with a Run.

### Settings
-   SeedData added to specify initial Users and their Permissions.
-   Some settings were added to the Terraform section for GitLab integration:
    -   **GitlabApiUrl** - base URL to the API of the GitLab instance to use, for example: [https://gitlab.mydomain/api/v4/](https://gitlab.staging.anvil.cert.org/api/v4/).
    -   **GitlabToken** - A GitLab Personal Access Token to be used by Caster when calling the Gitlab API.
       -  Additionally, a `gitconfig` file should be configured on the system running Caster API as follows. This `gitconfig` causes git to transparently substitute the URL containing the token anytime the token-less URL is referenced. The tokens do not have to be the same, but they should have the same visibility to the module projects.
          `[url] "https://git-access-token:[insert-token-here]@gitlab.mydomain/"] insteadOf = https://gitlab.mydomain/`
    - **GitlabGroupId** - Id of a Group in GitLab that will house Terraform Modules to be processed by Caster.

## Version 1.0.0

Initial release.