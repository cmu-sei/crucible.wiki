## Version [2.1.0](https://github.com/cmu-sei/crucible/releases/tag/steamfitter-api-2.1.0)

>Steamfitter API 2.1.0 requires Steamfitter UI 2.1.0. Also note: Foreman has been integrated into Steamfitter.

### Enhancement Details

- Scenarios now have the ability to expire.
- Administrators can now provide VM credentials for Steamfitter use.

### Fix Details

- User results now show all results properly.

There are no known issues to report in version 2.1.0.

## Version [2.0.5](https://github.com/cmu-sei/crucible/releases/tag/steamfitter-api-2.0.5)

There are no enhancement details or known issues to report in version 2.0.5.

### Fix Details

Fixed an issue where application did not restart if database was not ready.

## Version [2.0.4](https://github.com/cmu-sei/crucible/releases/tag/steamfitter-api-2.0.4)

>Steamfitter API version 2.0.4 **requires** Steamfitter UI version 2.0.4.

### Enhancement Details

- Tasks can now be (re)executed based upon interval settings until the desired result is achieved. 
- Passwords no longer show in the task input strings.
- Added ability to create a new task from a result displayed on the History tab.

### Fix Details

- Fixed an issue where deleting a Scenario Template deleted the associated Scenarios.
- Fixed an issue where deleting a Task deleted associated Results.

### Known Issues

There are no known issues to report in version 2.0.4.

## Version [2.0.3](https://github.com/cmu-sei/crucible/releases/tag/steamfitter-api-2.0.3)

>Steamfitter API version 2.0.3 requires Steamfitter UI version 2.0.3.

### Enhancement Details

- The ability to create and execute a dependent task tree in the task builder then move or copy it to a scenario template or scenario has been added.
- Task history filtering options are all functional in this release.
- The ability to re-execute a task based on interval settings until a desired status is achieved has been added.
- All task parameters are now displayed in both task and result details and password parameters are hidden.

There are no fix details or known issues to report in version 2.0.3.

## Version [2.0.2](https://github.com/cmu-sei/crucible/releases/tag/steamfitter-api-2.0.2)

### Enhancement Details

Steamfitter now provides a view showing all VMs that a task ran against with result status and the ability to drill into individual VM status details.

### Fix Details

There are no fix details to report in version 2.0.2.

### Known Issues

There are no known issues to report in version 2.0.2.

## Version [2.0.1](https://github.com/cmu-sei/crucible/releases/tag/steamfitter-api-2.0.1)

>**Breaking Change:** System Administrator needs to add multiple files into Stackstorm. 
   >- `/opt/stackstorm/packs/vsphere/actions/get_vms_with_uuid.py`
   >- `/opt/stackstorm/packs/vsphere/actions/get_vms_with_uuid.yaml`
   >- `/opt/stackstorm/packs/vsphere/actions/guest_process_run_fast.py`
   >- `/opt/stackstorm/packs/vsphere/actions/guest_process_run_fast.yaml`

### Enhancement Details

- Steamfitter now provides real-time updates of Scenario Templates, Scenarios, Tasks, and Results.
- Individual VM results are now available in real-time instead of waiting for all VMs to return a result before displaying.
- Steamfitter API project was updated to .NET Core 3.1.

### Fix Details

There are no fix details to report in version 2.0.1.

### Known Issues

There are no known issues to report in version 2.0.1.

## Version [2.0.0](https://github.com/cmu-sei/crucible/releases/tag/steamfitter-api-2.0.0)

We recommend upgrading all Crucible apps to version 2.0.0. 

>**Breaking change!** `DispatchTaskProcessIntervalMilliseconds` becomes `TaskProcessIntervalMilliseconds`, and `DispatchTaskProcessMaxWaitSeconds` becomes `TaskProcessMaxWaitSeconds`.

### Enhancement Details

- Nouns (i.e., terminology) have been updated in all Crucible apps.
- Permissions to prevent execution of tasks on VMs for which the user does not have Player access have been implemented.

### Fix Details

There are no fix details to report in version 2.0.0.

### Known Issues

There are no known issues to report in version 2.0.0.

## Version [1.1.7](https://github.com/cmu-sei/crucible/releases/tag/steamfitter-api-1.1.7)

This version requires `player.api 1.0.3` or greater.

### Enhancement Details

- There are no enhancement details to report in version 1.1.7.

### Fix Details

- Fixed issue where subtasks were not getting executed properly.
- Fixed issue where communication with the `player.api` did not happen properly over `https:` and therefore got rejected.
- Calling `getMyExercises` from `player.api` instead of from `getExercises`.
- Now properly fail if no tasks created when calling Foreman.

### Known Issues
- There are no known issues to report in version 1.1.7.

## Version [1.1.5](https://github.com/cmu-sei/crucible/releases/tag/steamfitter-api-1.1.5)

### Enhancement Details

- Added the ability to copy dispatch tasks.
- Query Stackstorm for a list of VMs when starting a session.

### Fix Details

- Fixed an issue where Stackstorm token expired causing a failure in querying Stackstorm.

### Known Issues

There are no known issues to report in version 1.1.5.

## Version 1.1.3

### Enhancement Details

There are no enhancements to report in version 1.1.3.

### Fix Details

Fixed bug when attempting to copy scenario tasks.

### Known Issues

There are no known issues to report in version 1.1.3.

## Version 1.1.2

Initial release.