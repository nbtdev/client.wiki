Several built-in roles are pre-defined within the NBT League System, and transcend all leagues. These are (listed in descending order of access level) 
* Site Admin
* Developer
* League Admin (Precentor)
* League Asst. Admin (Demi-Precentor)
* Faction (Team) Leader
* Faction (Team) Member
* Guest

Any registered account in the system has at least one of these roles. Cases where an account may have more than one role occur primarily when a user is both a team leader/member or guest, and also a league assistant admin. Rarely, if ever, due to the level of access they have to all league data, will a Site Admin, Developer or League Admin be a member of an active team in their league. League assistant admins are generally regarded by the league community as above suspicion when it comes to dealing with other teams' sensitive data, but still are typically allowed less access than the full league admin (but more than a single team leader).

## Faction-Level Roles
An additional level of role definition can occur within each team/faction in a league. This additional flexibility is intended to allow teams to provide limited access to faction data (for instance, a drop commander needs to be able to access per-drop data about drop conditions, combat units available, etc., without also having access to the faction's economic or unit production controls). Each faction can therefore define their own roles, and assign those roles to one or more players on their team.

## Access Control Lists (ACLs)
ACLs are how roles are matched to resource access. The built-in roles above all have pre-defined access to various resources within their league (or, for site admins and developers, across all leagues), and this access cannot be changed or removed.

Custom, faction-defined roles, however, can be granted access to any of the resources in their faction that support access control at that level of granularity. For instance, the above Battle Commander (BC) role may be able to view the Battle list data, but not the Factory and Diplomacy data. Additionally, the BC may be able to update ongoing battles (i.e. battle logging), but not launch new ones (perhaps by preventing access to jumpship data). 

An example ACL matrix for the Battle Commander then might be:

Resource             | View | Change | Delete
---------------------|------|--------|-------
Jumpship Management  |   N  |   N    |   N
Battle Reporting     |   Y  |   Y    |   N
Diplomacy Management |   N  |   N    |   N
Economy Management   |   N  |   N    |   N
Factory Management   |   N  |   N    |   N

while, for a "Executive Officer" role, the matrix might look like

Resource             | View | Change | Delete
---------------------|------|--------|-------
Jumpship Management  |   Y  |   Y    |   Y
Battle Reporting     |   Y  |   Y    |   N
Diplomacy Management |   N  |   N    |   N
Economy Management   |   Y  |   Y    |   N
Factory Management   |   Y  |   Y    |   N

## Role Promotions
With the exception of Site Admin, each built-in role can make changes to accounts of those _strictly below_ their own. Site Admin can make changes to all accounts without restriction.

For example
* A League Admin (Precentor) can elevate a Faction (Team) Leader or Faction (Team) Member or Guest, to League Asst. Admin (Demi-Precentor) _for their league only_
* A Faction (Team) Leader can elevate a Faction (Team) Member or Guest, to Faction (Team) Leader role, without the intervention of league administration; typically elevation of Guest requires the Guest first to join the team via the [Faction (Team) Invitation/Application](https://github.com/nbtdev/client/wiki/Team-Invitation-Application) mechanic