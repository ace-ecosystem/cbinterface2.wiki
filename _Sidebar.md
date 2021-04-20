  # CBInterface
  * [Home](./Home)
  * [Configuration & Setup](./Configuration)
    * [API Access](./Configuration#api-access)
       * [PSC API Permissions](./Configuration#psc-api-permissions)
       * [PSC Live Response](./Configuration#psc-adding-live-response-credentials)
    * [Multiple CB Environments?](./Configuration#carbon-black-environment-selection)
    * [Time Zone](./Configuration#your-timezone)
  * [Functionality](./Functionality)
    * CB Product Independent
      * [Process Querying](./ProcessQuerying)
      * [Process Investigation](./ProcessInvestigation) 
      * [Live Response](./LiveResponse)
        * [Commands](./LiveResponse#live-response-commands)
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
    * CBC/CB PSC Only
      * [Device Queries](./DeviceQueries)
      * [Intel](./Intel-&-Detection)
        * [Watchlists](./Intel-&-Detection#watchlists)
        * [Feeds](./Intel-&-Detection#feeds)
        * [Alerts](./Intel-&-Detection#alerts)
        * [Migrations](./Intel-&-Detection#migrations)
      * [Universal Binary Store (UBS)](./UBS)
    * CB Response Only
      * [Sensor Queries](./Response-Only-Functionality#query-sensors-response-only)
      * [Watchlists](./Response-Only-Functionality#response-watchlists)
  * [How-To & Examples](./User-Guide)
    * [Remediating Malware Infection](./User-Guide#remediating-a-nanocore-infection)
    * Live Response
      * Collect a File
      * Kill a Process
      * Collecting Browsing History
      * Remediation Script
      * Delete a File
      * [Containing Device](./LiveResponse#endpoint-containment)
      * [Close LR Session](./LiveResponse#close-a-live-response-session)
    * [Download Binary from CBC UBS](./UBS#example-download-binaries-from-the-cbc)
    * Creating Playbooks
    * [Response to PSC Migration](./User-Guide#migrate-response-watchlists-to-psc-edr-intel)
    * [Search for Alerts on host](./Intel-&-Detection#example-search-for-alerts)
    * [Tune a Query based PSC Watchlist](./Intel-&-Detection#example-update-an-watchlist-report-ioc-query)
