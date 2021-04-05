# Functionality

The purpose of this section is to outline or document the implemented functionality.

Functionality that's dependent on or only works with a certain type of Carbon Black product will only show up in the `cbinterface` command line if that respective [product is configured](https://cbapi.readthedocs.io/en/latest/getting-started.html).

Functionality that works independent of configured product:

 * [Process Querying](./ProcessQuerying)
 * [Process Investigation](./ProcessInvestigation)
 * [Live Response](./LiveResponse)
    * [Commands](./LiveResponse#live-respoonse-commands)
    * [Collection](./LiveResponse#live-response-collection)
    * [Remediation](./LiveResponse#live-response-remediation)
    * [Playbooks](./LiveResponse#live-response-playbooks)
    * [Scripted Live Response](./LiveResponse#live-response-remediation-scripts)
    * [Quarantine/Isolation/Containment](./LiveResponse#endpoint-containment)
    * [General/Other](./LiveResponse#general-live-response-commands)
       * [Put files](./LiveResponse#put-file)
       * [Execute commands](./LiveResponse#execute)
    * Enumerations
    * [Sessions](./LiveResponse#live-response-sessions)

Functionality specific to Carbon Black PSC:

  * [Device Queries](./DeviceQueries)
    * [Intel](./Intel)
      * [Watchlists](./EDR-Watchlists)
      * [Feeds](./Feeds)
      * [Alerts](./Alerts)
      * [Migrations](./Migrations)
    * [Universal Binary Store](./UBS)

Functionality specific to Carbon Black Response:

  * [Sensor Queries](./Response-Only-Functionality#query-sensors-response-only)
  * [Watchlists](./Response-Only-Functionality#response-watchlists)
