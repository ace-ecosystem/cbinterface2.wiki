## CbInterface User Guide

This section is a work in progress. So if you have a question about anything, contact me and I'll answer it. If there is interest, I'll create more documentation around any subject.

Also, if you find any issue at all, let me know and I'll fix it. Additionally, feel free to contact me with general questions or anything else and I will try and help. Open an issue on Github or email me.


  * Process Analysis & Investigation
  * Live Response
    * Collect a File
    * Kill a Process
    * Collecting Browsing History
    * Remediation Script
    * Delete a File
    * [Containing Device](./LiveResponse#endpoint-containment)
    * [Close LR Session](./LiveResponse#close-a-live-response-session)
  * [Download Binary from CBC UBS](./UBS#example-download-binaries-from-the-cbc)
  * [Creating Playbooks](./User-Guide#creating-a-playbook)
  * [Response to PSC Migration](./User-Guide#migrate-response-watchlists-to-psc-edr-intel)
  * [Search for Alerts on host](./Intel-&-Detection#example-search-for-alerts)
  * [Tune a Query based PSC Watchlist](./Intel-&-Detection#example-update-an-watchlist-report-ioc-query)

### Creating a Playbook

In this example, I will create a playbook that downloads a file, executes a couple commands, and uploads a file.

First, write the `playbook.ini` template file to have something to start with:

```
$ cbinterface live-response hostname playbook --write-template 
2021-04-08 18:08:33 analysis cbinterface.cli[14333] INFO  + wrote playbook.ini
```

Make sure and read the comments in that `playbook.ini` template.

Next, I edited the contents of the `playbook.ini` to be the following:

```
[overview]
name=Full Collection
description=Execute a full live response collection on this host.

[command_download_lr]
operation=download
file_path=/opt/skelator/collection/lr.exe
client_file_path={WORK_DIR}\lr.exe

[command_extract_lr]
operation=run
command=lr.exe -y
wait_for_output=no
wait_for_completion=yes

[command_execute_collection]
operation=run
command=C:\Program Files\Confer\temp\lr\win32\tools\collect.bat
wait_for_output=no
wait_for_completion=yes
; 30 minute timeout ( should take less than 10 )
wait_timeout=1800

[upload_result]
operation=upload
path={WORK_DIR}\lr\win32\output\{HOSTNAME}.{WILDMATCH}.7z
post_completion_command=streamline.py *.7z
```
Everything in brackets is a placeholder for a predefined value that `cbinterface` will add (details in `playbook.ini`), except for the "{WILDMATCH}". The "{WILDMATCH}" is a special directive for the upload command that can be use on the `path` variable to match on files that look like the file in the `path` variable.

Finally, I saved that file to `full_collection.ini` and added it to the global config playbook section, seen below:

```
$ cat /etc/carbonblack/cbinterface.ini 
[playbooks]
full_collect=/etc/carbonblack/playbook_configs/full_collection.ini
```
Hopefully that's pretty self explanatory after reading the comments in the `playbook.ini` template file.



### Migrate Response Watchlists to PSC EDR Intel

There are three different ways to migrate Response Watchlists to PSC EDR Watchlists:

1. One-to-One
2. Many-to-One
3. Many-to-Two (Not connected to CLI)

All of the above use the `yield_reports_created_from_response_watchlists` to convert Response Watchlists into PSC EDR Reports. That function converts the Response queries to valid PSC EDR queries. If a query doesn't validate/convert, a log is generated and it is skipped. If it does validate, a Report is generated. If the Watchlist, in Response, was really slow or had errors the resulting PSC EDR Report will be set to "ignore" automatically. Additionally, I passed all the available context about the Response Watchlist into the description of the resulting Reports.

> NOTE: I've found that the order of operation has changed and parenthese must be put around `OR` items if they were not previously.
> This means you need to review all watchlists where you use `OR` and make sure parentheses are appropriately placed around the OR'd items.

> This example response query: process_name:schtasks.exe cmdline:"\"DHCP Monitor\"" OR cmdline:"\"WAN Host\""

> Would become: process_name:schtasks.exe process_cmdline:"\\"DHCP\\ Monitor\\"" OR process_cmdline:"\\"WAN\\ Host\\""

> And needs to be like: process_name:schtasks.exe (process_cmdline:"\\"DHCP\\ Monitor\\"" OR process_cmdline:"\\"WAN\\ Host\\"")

#### The Migration Strategy

With over over 300 custom Response Watchlists, here is the strategy I used to migrate them to PSC EDR Watchlists:

1.  First, I separated the watchlists with true positive detections and low FP rates using our ACE Alert metrics. I put the names of these Watchlists into a txt file and then exported them from response using the following command:

    `cat ~smcfeely/working/cbmigration/uniq.high_fidelity.watchlists.txt | cbinterface response_watchlist --watchlist-names-from-stdin -json > high_fid.response_watchlists.json`

2. Next, I used the command below to import these Response Watchlists into a single PSC EDR Watchlist I called "ACE Higher Fidelity Response Watchlists":

    `cbinterface intel migrate ~smcfeely/working/cbmigration/high_fid.response_watchlists.json --many-to-one`

3. After that, I exported the remaining custom Response Watchlists into another json file and called the `convert_response_watchlists_to_grouped_psc_edr_watchlists` function from a python terminal to organize  the Response Watchlists into *two* PSC EDR Watchlists, one for Response Watchlists that have never had a hit and then the ones remaining are lower fidelity and went into a "Low Fidelity" PSC EDR Watchlist.
