## Context

LDAP workgroups are administered by the ETD Service Manager.

From the launch of the ETD submission service in Fall 2009, through July 2020, user access to the different ETD VMs (e.g. prod, UAT) and ETD quarterly reports was managed in settings files, requiring developer or ops cycles for updates to be deployed. The work cycle to decouple the ETD application from Fedora 3 in Summer 2020 provided an opportunity to switch user access management from config file lists to Stanford LDAP workgroups. Using LDAP workgroups for access management allows the ETD Service Manager to manage user access without depending on DLSS Operations staff or developers for assistance.

## Workgroups

Three LDAP workgroups were created to manage access to various ETD application components.

- **sdr:etds-sul-staff** - For Stanford Libraries staff management of Electronic Theses and Dissertation submissions
- **sdr:etds-registrar-staff** - For SU Registrar and UIT Administrative Services staff ETD management purposes
- **sdr:etds-quarterly-reports** - For Stanford Coordinate Libraries access to ETD quarterly reports

Stanford's [Workgroup Manager](https://uit.stanford.edu/service/workgroup) service is used to manage workgroups. The ETD Service Manger is the administrator for the sdr:etds workgroups. In addition, any DLSS staff member with sdr stem management permissions is able to manage the above-listed workgroups. 