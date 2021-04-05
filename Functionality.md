# Functionality

The purpose of this section is to outline or document the implemented functionality.

Functionality that's dependent on or only works with a certain type of Carbon Black product will only show up in the `cbinterface` command line if that respective [product is configured](https://cbapi.readthedocs.io/en/latest/getting-started.html).

Functionality that works independent of configured product:

 * [Process Querying](./ProcessQuerying)
 * [Process Investigation](./ProcessInvestigation)
 * [Live Response](./LiveResponse)
    * [Collections](./LR-Collections#editing-your-configuration-file)
    * [Remediations](./LR-Remediations#how-to-use-out-of-the-box-functionality)
    * [Playbooks](./LR-Playbooks)
    * [Scripted collections/remediations](./LR-Scripted)
    * [Quarantine/Isolation/Containment](./LR-Containment)
    * [General/Other](./LR-Generic)
      * [Put files](./LR-Generic#put-file)
      * [Execute commands](./LR-Generic#execute)
 * [Enumerations (limited)](./Enumerations)
 * [Sessions (limited)](./LR-Sessions)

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
