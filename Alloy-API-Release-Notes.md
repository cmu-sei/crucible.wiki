## Version [2.0.3](https://github.com/cmu-sei/crucible/releases/tag/alloy-api-2.0.3)

There are no enhancement details or known issues to report in version 2.0.3.

### Fix Details

Fixed an issue where deleting a player VM after the view was deleted caused permissions errors.

## Version [2.0.2](https://github.com/cmu-sei/crucible/releases/tag/alloy-api-2.0.2)

There are no enhancement details or known issues to report in version 2.0.2.

### Fix Details

Fixed an issue where application did not restart if database was not ready.

## Version [2.0.1](https://github.com/cmu-sei/crucible/releases/tag/alloy-api-2.0.1)

We recommend upgrading all Crucible apps to version 2.0.0.

>**Breaking Change!** Improved application cleanup when a failure occurs has been implemented. `ApiClientEndFailureMaxRetries`  and `ApiClientLaunchFailureMaxRetries` added; `ApiClientFailureMaxRetries` removed.

### Enhancement Details

- Nouns (i.e., terminology) have been updated in all Crucible apps.

### Fix Details

- Application is now able to recover from intermittent database connectivity issues.
- Upgraded from .NET 2.2 to .NET 3.1.

### Known Issues

There are no known issues to report in version 2.0.0.

## Version [1.0.4](https://github.com/cmu-sei/crucible/releases/tag/alloy-api-1.0.4)

### Enhancement Details

- Added error messaging that gets displayed when Alloy has a failed lab deploy.
- Added `view_id` to Caster variables list. This value is currently the same as `exercise_id`, which has been deprecated. 

### Fix Details

There are no fix details to report in version 1.0.4.

### Known Issues
There are no known issues to report in version 1.0.4.

## Version 1.0.3

### Enhancement Details
- When Definitions are created, they are only visible to Content Developers and System Admins. Checking **Publish for Use** makes them visible to all users.
- Definitions now use Dynamic Hosts only when **Use Dynamic Hosts** is checked.

### Fix Details

There are no fix details to report in version 1.0.3.

### Known Issues

There are no known issues to report in version 1.0.3.

## Version 1.0.2

> Alloy version 1.0.2 requires caster.api version 1.1.1 or later for some features. 
### Enhancement Details 
- Added `/implementations/{id}/redeploy` endpoint to redeploy the Caster Workspace of a running Implementation (requires caster.api version 1.1.1).
- Added `exerciseId` to created Steamfitter session.

### Fix Details 
Fixed crash on Implementation launch and end when no Caster Directory is specified in the Definition.

### Known Issues

There are no known issues to report in version 1.0.2.
## Version 1.0.1
> Alloy API version 1.0.1 requires caster.api version 1.1.0 or later. 

All Caster Workspaces are now created with the `DynamicHost` field set to `true`. This functionality ***must*** be configured in Caster or Alloy labs will ***not*** work. For additional details, see the Caster documentation.
## Version 1.0.0
Initial release.
