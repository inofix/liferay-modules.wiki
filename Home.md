## Welcome!

The liferay-modules wiki comprises basic installation and setup information for liferay-modules by Inofix.

## Contact Manager

### Installation

TODO

### Permissions

By default only site-members may VIEW contacts created in their respective site-scope. 

If you need a more liberal setup, reconfigure the contact-manager's permissions via

Admin -> Control Panel -> Users -> Roles

Select the "Site Member" Role and switch to the "Define Permissions" tab. 

Search for "contact-manager" and check in the "Resource Permissions" sections all privileges that should be given to site-members by default. 

You may also create a new role (e.g. "Contact Editor"), add the respective privileges and add only selected site-members to "Contact Editor" role.

In order that users of the "Site Member" role can use the Asset-Publisher's Add -> Contact make sure that the site-member role has the "Access in Control Panel" privilege enabled for the "contact-manager". When you add the "Access in Site Administration" privilege by default the "Sites > Site: Go to Site Administration" privilege is added, too which can safely be removed.
