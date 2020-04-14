**Player** is the centralized interface where participants, teams, and administrators go to engage in a cyber event. In Player, participants view teams, applications, virtual environments, and third-party applications. The event experience is highly customizable by content developers.

Player is meant to: 

- Provide a platform for individual participants on a team to view content in an exercise.
- Allow for quick navigation between various applications in the Crucible framework.
- Allows administrators to set which teams can see which applications.

Applications can use Player roles and permissions as needed. Notifications can be sent to individual users, teams, or the entire exercise by an administrator or an application with proper permissions.

Player is ***not*** meant to:

- Control any authentication or content within any application that it displays in a content panel.
- Provide any mechanisms for individual applications to communicate with each other.
- Provide any default applications.  However, some common applications can be consumed within an exercise.

Descriptions of the common applications used in Player can be found in the [Player Applications](https://github.com/cmu-sei/crucible/wiki/Player-Applications) document.

## Player Reference

### Exercise

An _exercise_ is the highest-level construct in Player.

### User

A _user_ who is identified in an Identity Server configured for the Player system is automatically added into Player upon the first login.  In addition, users can be pre-loaded into Player using the Player API which is described later.

> **Note:**  **IdentityServer4** is an **OAuth 2.0** framework that is used by the Software Engineering Institute to authenticate users.  Some Identity servers are configured to authenticate using CAC cards while others are user/password based - depending upon the location of the system.


### Applications

Every Exercise contains _applications_.  Applications are nothing more than a URL pointing to an application that is served elsewhere through a content panel in the Player user interface.  If the application requires authentication, we recommended you configure it to use the same identity server used by Player for the best user experience.


### Application Templates

For applications that are used often but require slight modifications such as URL variations, _application templates_ are created to allow for administrators to easily add new applications to an exercise without typing in all of the information required.

### Teams

A _team_ represents a group of individuals who are logged in.  Each team can be configured to view a particular set of applications and be granted team-level roles/permissions.

### Roles / Permissions

A _permission_ in Player is set up to be generic and configurable for applications.  Applications can use these permissions by accessing the permission values using the Player API if necessary.  A Permission is set up as a key value pair; however, each key is not required to have a value.  Having the permission set for a user or team may be enough to determine the logic in the application; however, a value can be added as well for more complicated permission logic.

> **Note:**  ExerciseAdmin and SystemAdmin are permanent permissions that cannot be edited or deleted.

_Roles_ in Player make up a group of permissions. 

## Player Features Overview

### Collapsible Navigation Panel

The _navigation panel_ can be collapsed to provide more room for application content. Likewise, when collapsed, the navigation panel can be expanded.

### Content Panel

The _content panel_ displays the selected application in an iFrame.  The iFrame points to the URL specified by the administrator.  The application administrator is responsible for all authentications and content after this point.  Player acts as a platform to display content, but has no control of the application running within the content panel.

### Notifications

If an application wanted to send a message to a particular user, team, or entire exercise, the REST API provides a mechanism for a  _notification_ to be displayed at the bottom of the content panel.  In addition, OS system notifications can be displayed if the user gives permission to the browser to display system notifications.  A history of notifications is also provided.

### Users on Multiple Teams

Player fully supports users that are on multiple teams.  Any such user, when logged in, can switch their view by using the Team drop-down.

### Player Administration

If a user is given `SystemAdmin` or `ExerciseAdmin` rights, they have the ability to edit the exercise.

### Player API

A fully functional REST _API_ is provided to both Player and any application that chooses to use the API.  Note that most API functionality may require `ExerciseAdmin` rights.  For more information on the REST API, ask a Player administrator.