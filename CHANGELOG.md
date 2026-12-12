# Changelog

All notable changes to UiPathOrch are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed

- **A drive that lacks a scope no longer blocks the other drives of its organization.**
  Organization data (`Pm*` users, groups, licences, tenants and the rest) is fetched once and
  shared by every drive of the organization, and so was a failure: when a drive whose external
  application had no `PM.License` scope met a 403 on `Get-PmLicenseServiceAllocation`, a signed-in
  user's drive in the same organization answered `"Error"` without sending a request, though it
  would have been allowed, until `Clear-OrchCache`. A failure is now remembered for the drive
  that met it alone. The data is still shared, so once any drive has read it, a drive whose own
  request failed is served it too. `Clear-OrchCache` still clears the whole organization's entries.
- **`Get-PmLicenseServiceAllocation` and `Set-PmLicenseAllocation` read the organization's tenant
  allocations once.** Reading one tenant's service licences fetched the whole organization's
  tenant allocations again, past the cache, so a four-tenant organization sent the same request
  five times. It now comes from the cache the cmdlets already filled.
- **Copying a queue no longer falls back to the default retention policy when the source's could
  not be read.** From an on-premises Orchestrator the retention setting is a separate request, and
  its failure was ignored: `Copy-OrchQueue` and `Copy-Item` created the queue with Delete after 30
  days, with no error or warning, whatever the source had. Now that queue is not created, an error
  says why, and the copy goes on to the next one. `Get-OrchQueue -ExportCsv` likewise reports an
  error and leaves the queue out, instead of writing a row with empty retention columns.

## [1.26.0] - 2026-11-22

UiPathOrch works on Linux and macOS as it does on Windows: sign-in and pages that cannot open a
browser show their URL, and time zones are ones Orchestrator accepts. An expired personal access
token fails at once instead of retrying without end.

### Fixed

- **An expired or revoked personal access token fails at once, with the cause.** Every request
  answered 401, and the drive signed in again and again (hundreds of 401s in 40 seconds) without
  ever returning; Ctrl+C did not stop it. Now the first 401 ends it with a message saying the
  token has most likely expired or been revoked, and to put a new one in `AccessToken`
  (`Edit-OrchConfig`) and run `Import-OrchConfig`. A 401 during a sign-in no longer starts
  another sign-in, and Ctrl+C stops a sign-in in progress. All operating systems.
- **`Remove-OrchMachineClientSecret` works on Automation Cloud again.** Cloud now answers 405 to
  the route the cmdlet used, so no secret could be deleted there. It tries Cloud's route first and
  falls back to the former one, which Orchestrator 24.10 and Automation Suite still take.
- **Linux and macOS: time zones Orchestrator accepts.** Orchestrator takes Windows time-zone ids
  only, but `New-OrchTrigger`, `Update-OrchTrigger`, `Update-OrchMachine` and
  `New-OrchTestSetSchedule` sent the OS's IANA id by default (`Etc/UTC`, `Asia/Tokyo`), which was
  rejected; `-TimeZone` was resolved against, and completed from, the IANA list, so a zone picked
  from the completion failed too. The local zone is now converted to its Windows id (`UTC` when it
  has none), and `-TimeZone` takes and completes the Windows names, as on Windows.
- **Linux: the sign-in URL is shown where no browser can be opened.** Over SSH (no `DISPLAY` or
  `WAYLAND_DISPLAY`) the PKCE sign-in failed with "no DISPLAY environment variable specified". It
  now prints the authorize URL to open in any browser, with the `ssh -L` line that forwards the
  redirect port when that browser runs on another machine. Because `xdg-open` cannot report a
  browser that fails after it returns, the URL is shown on Linux after every launch.
- **Linux: pages that cannot be opened in a browser show their URL.** `Invoke-Item` on a folder,
  `Open-OrchJob`, `Edit-OrchProcess` and the links of the shadow providers returned without a
  word when no browser could start, or let the raw error through when no handler was installed.
  They now warn with the URL, and on Linux show it after a launch too.
- **Linux: `Import-OrchBucketItem` uploads files that differ only in case.** `Case.txt` and
  `case.txt` are two files on Linux, and the bucket keeps both, but the second was skipped as a
  duplicate without a word.
- **Linux: the module says where the prompt went.** `Open-OrchLogLocation` moved to the log folder
  without saying so; it now says where it went and that `popd` returns. On the first run with no
  configuration, importing the module no longer moves the prompt to the configuration folder; it
  names the file to edit instead.
- **`Import-OrchConfig` run from inside an Orch drive works on Linux and macOS.** It stepped out of
  the drive to `C:`, which does not exist there; it now goes to the home folder.
- **The documentation says how to make folders on Linux and macOS.** There `mkdir`, `md` and
  `rmdir` are the system's commands, not PowerShell's, and do not reach an Orch drive; use
  `New-Item -ItemType Directory` and `Remove-Item`.
- **`Copy-Item` with several source paths no longer leaves a false "copied as an independent
  asset" warning.** Given an array or a wildcard, it copies one path after another, and a
  shared asset, queue or bucket is linked when the folder holding its counterpart is copied.
  When that folder came in a later path, the first path had already warned that the entity was
  copied as an independent one, and the warning stayed although the sharing was then
  reproduced. Now one report covers the whole command: a warning is given once, and when a
  later path links the entity, a second line says the earlier warning no longer applies. The
  copy itself was right before too.
  - An array of paths (`Copy-Item A,B,C`) was not recognised as one command at all, unlike a
    wildcard, so the folder progress bar also restarted its count on every element. In Test
    Manager, `Copy-Item Tm:\A,Tm:\B Tm2:\NEW` copied both projects into `NEW`; the refusal of
    several projects into one named project applied only to a wildcard. Both now hold for an
    array too.

## [1.25.0] - 2026-11-10

Tenants and their services can be managed, a copy no longer creates an entity without a reference it
could not look up, and the task cmdlets work in modern folders.

### Added

- **Tenants and their services can be managed**, with the API of `uip admin tenants`:
  `New-PmTenant` creates a tenant (`-Service`, `-Region`, `-Environment`, `-Color`),
  `Update-PmTenant` renames it or changes its environment tag or color, `Enable-` and
  `Disable-PmTenant` (with `-Reason`) switch it on and off, `Remove-PmTenant` soft-deletes it,
  and `Restore-PmTenant -Id` brings it back where the organization allows it (Automation Suite;
  Automation Cloud refuses it, and the cmdlet says so). `Add-`, `Remove-`, `Enable-` and
  `Disable-PmTenantService` provision and switch services such as Test Manager, and
  `Get-PmAvailableService` lists the services a tenant can have.
  - A tenant write is asynchronous and one at a time per tenant. The cmdlets wait until it has
    finished, and while another operation is still running on the tenant (as it is for minutes
    after a new tenant reads Enabled), they wait and retry instead of failing; `-NoWait` returns
    at once.
  - A service every tenant always keeps (Orchestrator, and others the catalog marks
    `isAlwaysProvision`) is refused by `Remove-` and `Disable-PmTenantService` before anything
    is sent: the API answers success and keeps it.
  - Removing, disabling a tenant and removing, disabling a service ask for confirmation.

- **`Copy-Item` copies a folder under a new name**, as it does on the file system:
  `copy -Recurse .\Finance Finance2` creates `Finance2` as the copy of `Finance` when
  `Finance2` does not exist. A destination that exists is still the folder to copy into.
  Only the copied folder takes the new name; its subfolders keep theirs. The parent must
  exist, and the drive root and a personal workspace cannot be copied to a new name. Several
  sources into a new name behave as on the file system: an array copies the first as the new
  name and puts the rest under it, a wildcard refuses the matches after the first.

- **`Get-OrchTaskData` reads a task's data**: the values of its form (attachments among them)
  and the action it was completed with, which `Get-OrchTask` does not carry. `.Data.<Field>`
  reads a value. Pipe tasks from `Get-OrchTask` or `Get-OrchTaskAcrossFolder`; each is read in
  its own folder, which the endpoint requires.

### Changed

- **`*-OrchActionCatalog` are renamed `*-OrchTaskCatalog`** (`Get-`, `New-`, `Copy-`,
  `Compare-`, `Remove-`), after the API (`/odata/TaskCatalogs`) and the Action Center screens,
  which call them task catalogs; tasks were already `*-OrchTask`. The former names still work once
  the module is loaded, but are not aliases, so tab completion does not offer them; unlike the
  current names, they do not load the module by themselves. `-ExportCsv` without a file name now
  writes `ExportedTaskCatalogs.csv`.
- **The `OR.Users.Read` warning is given when it matters, once**: `Import-OrchConfig` no longer
  warns about it for every drive whose Scope lacks it. The first time such a drive's folders are
  read and its personal workspace is missing for that reason, one warning says so and how to fix
  the Scope.
- **Tasks come in Action Center's order**: the most urgent first (Critical, High, Medium, Low),
  and within a priority the one waiting longest. They came newest first. `Get-OrchTask` still
  lists them folder by folder; `Get-OrchTaskAcrossFolder` shows one table across the folders,
  with the folder as a column, as Action Center does.
- **`New-OrchMachine` returns an `ExtendedMachine`, and `New-` / `Copy-PmExternalApplication` an
  `ExternalClient`**, the same types the `Get-` cmdlets return. They were `CreatedMachine` and
  `ExternalClientCreated`, empty subclasses that existed only to show a different view; the view
  is now chosen by an added type name (`ExtendedMachine#Created`, `ExternalClient#Created`), so
  what is displayed does not change. Only a script that checks for the former type names
  (`-is [UiPath.PowerShell.Entities.CreatedMachine]`) notices.
- **`Get-OrchLicenseRuntime` shows `IsLicensed` as True / False**, like every other true/false
  column. It was a green or orange dot, which told nothing wherever the output loses its colors
  (redirected to a file, or captured as plain text, as some AI agents capture it), and the only
  colored value in the module's views.

### Fixed

- **A copy whose reference lookup fails is not created half-way.** When a copy cmdlet could not
  look up something the copied entity refers to (a 403 for a missing OAuth scope, a network
  error), it created the entity without that reference: `Copy-OrchTrigger` created a trigger
  without its executor robots, which once enabled runs on any robot in the folder; an asset lost
  its per-user values, so the robot used the global value; a bucket, asset or unattended robot
  went to the default credential store; a test set schedule lost its calendar; users lost their
  groups or folder roles. Now that entity is not created, an error names what could not be looked
  up, and the copy goes on with the next one. A reference that the destination simply does not
  have is handled as before (a warning, and the reference left out or the entity skipped).
  - Some of these failures used to stop the rest of the folder (a source calendar or test case,
    a retention bucket); they now fail only the one entity.
  - `Copy-OrchProcess` created the process with the default retention policy (Delete after 30
    days) when the source's could not be read, and with an unmapped entry point when the entry
    points could not be read; now it does not create it. The retention setting is read before a
    process in a personal workspace is replaced, so a skipped copy leaves the existing one.
- **`New-` and `Update-OrchTrigger` / `-OrchApiTrigger` do not act on a name they could not
  resolve.** A `-CalendarName`, `-QueueDefinitionName`, `-ReleaseName` or `-TimeZone` that was not
  found, matched more than one, or could not be looked up (a 403 for a missing scope) was reported
  as an error, and the trigger was still sent to the server, so it could be created or updated
  without what was asked for: without the calendar, or as a time
  trigger in place of a queue trigger -- and `New-OrchTrigger` creates a trigger enabled and
  running every minute by default. Likewise when the robots of `-ExecutorRobots` or
  `-MachineRobots` could not be read, the trigger was created with no robots, so it would run on
  any robot in the folder. Now that trigger is skipped. A robot or machine name that matches
  nothing is still a warning, as in `Copy-OrchTrigger`. The error for a failed lookup now says what
  was being looked up.
  - The same holds for the other cmdlets that take a name: `New-` and `Update-OrchQueue`
    (`-Release`, the retention buckets), `New-` and `Update-OrchProcess` (the retention buckets),
    `New-` and `Update-OrchTestSetSchedule` (`-TestSetName`, `-CalendarName`) and
    `Update-OrchMachine` (`-MaintenanceTimeZone`). `Update-OrchQueue` also leaves the queue
    unchanged when its current retention settings cannot be read.
- **The `Copy-OrchTrigger` help describes `-Recurse` into a folder correctly**: the source folders
  are recreated under the destination (`Orch1:\Finance` into `Orch2:\Shared\Finance`); the example
  said all triggers went into the destination folder itself.
- **`Copy-OrchTrigger` and `New-OrchTrigger` document the scopes they need**: besides `OR.Jobs`,
  they read the folders and the processes (`OR.Execution`), and depending on the trigger or the
  parameters the queues, the calendars, the robots and the machines. The help listed `OR.Jobs`
  alone.

- **`Get-OrchTask` finds the tasks of a modern folder.** It used the endpoint for classic folders
  only, so it returned nothing in a modern folder; the tasks were visible only through
  `Get-OrchTaskAcrossFolder`. Tab completion of a task's Id or title used the same list.
- **`Remove-OrchTask` removes a task.** It sent a request the API does not have and failed with
  "Not Found". A removed task stays on the server as deleted; `Get-OrchTask` and
  `Get-OrchTaskAcrossFolder` now leave deleted tasks out (the cross-folder list showed them).
- **`Copy-Item` refuses to copy a folder into one of its own subfolders**, which was not
  checked; only a copy onto the folder itself was refused. Two drives on one tenant are
  recognised as one.
- **`Test-Path -PathType Container` is `False` for a folder that does not exist**; it was
  `True` for any path on an Orchestrator drive.
- **The progress bars of a Test Manager `Copy-Item` name the item, not its path**, in every
  stage: the steps, assignments and labels stages showed the full path
  (`Tm:\PRJ\nightly`), unlike the others. The project bar above still names both projects.

### Documentation

- **The README lists what each service covers**: for Orchestrator, the organization, licenses,
  Document Understanding and Test Manager, what can be read, written and copied to another
  tenant. It replaces the list of entity areas, which had gone stale (it gave Document
  Understanding "project and queue management" and Test Manager "test set operations").
- **The Action Center section of the cmdlet reference says what the screens call tasks**:
  "actions", while the API, the workflow activities and the cmdlets say tasks.

## [1.24.0] - 2026-11-05

Test Manager projects can be copied between tenants with one command, and the organization's
tenants and services can be read.

### Added

- **`Copy-Item Tm1:\PRJ Tm2:\[NEWPREFIX]` copies a whole Test Manager project**, also to another
  tenant or organization. It copies in the order of Test Manager's menu: requirements, test cases
  (with their steps, pre-/post-conditions and foreign reference), test sets (with their coverage
  setting), then the project settings that can be set (time zone and execution name format). Each
  item comes with its labels and test case assignments, which are re-created by id, not by name.
  `-ExcludeEntities` creates or finds the destination project only.
  - Copying into a project that already exists adds to it, so a copy that stopped partway can be
    run again. Items are matched with the destination's by name and, for test cases and
    requirements, foreign reference, both exactly (case included, leading and trailing spaces
    ignored). A one-to-one match is reused, and a reused test case with no steps gets the
    source's steps. Names that are not unique on either side cannot be matched one-to-one: those
    items are skipped with a warning that lists their objKeys, and `-Force` creates them as new
    items instead. A project setting is copied only while the destination still has its default.
  - Not copied, with a warning: linked automation, a test set's Orchestrator execution settings
    (folder, robot, machine, environment variables) and the project's default folder, since they
    point into the source's Orchestrator. Not copied: custom fields, attachments, executions and
    defects.
- **`Copy-TmTestCase`, `Copy-TmRequirement` and `Copy-TmTestSet`** copy the items whose names
  match a pattern, with the same matching and `-Force`, confirming item by item so that `-WhatIf`
  lists exactly what would be copied. Copied test cases join the destination's counterparts of the
  test sets and requirements they belong to, and `Copy-TmTestSet` / `Copy-TmRequirement` assign
  the test cases that already exist there, so the result is the same whichever runs first.
- **`Get-PmOrganization`, `Get-PmTenant` and `Get-PmTenantService`** read the organization, its
  tenants and each tenant's services from the Organization Management Service, the API behind
  `uip admin organizations` and `uip admin tenants`. `Get-PmOrganization` returns the
  organization's name, id, region, status and organization-level services (portal, identity,
  docs, ...). `Get-PmTenant` returns every tenant with its status, region and environment, also
  those no drive is mounted on. `Get-PmTenantService` returns one row per tenant and service
  (orchestrator, testmanager, dataservice, ...) with its status and URL, filtered by `-Tenant` and
  `-ServiceType`. Automation Cloud and Automation Suite only; a standalone Orchestrator has no
  such service and gets an error saying so.
- `Get-TmTestSetTestCase` and `Get-TmRequirementTestCase` output the test case's
  `foreignReference`, which tells test cases of one name apart (not in the default view; the CSV
  columns are unchanged). `Get-TmProjectSetting` outputs `executionNameFormat` and `folderKey`.
- The Other Providers guide has a section on copying a Test Manager project.

## [1.23.0] - 2026-11-04

Test Manager becomes writable: projects, requirements, test cases, test sets, manual test steps,
and the assignment of test cases to test sets and requirements can now be created and changed,
not only read and removed. Every `Get-Tm*` that has a matching `New-Tm*` or `Add-Tm*` takes
`-ExportCsv`, and the file it writes pipes back through `Import-Csv` into that cmdlet in another
project or tenant. That is enough to carry a project's contents by hand. It is the first step
towards copying Test Manager projects between tenants with a single command.

### Added

- **`New-Item Tm:\PREFIX` creates a Test Manager project**, with `-ProjectName` (defaults to the
  prefix) and `-Description`. Projects live directly under the drive root; a nested path is
  refused before any request. The prefix cannot be changed afterwards, since the API has no field
  for it, and `Rename-Item` changes only the display name.
- **`New-TmRequirement` / `Update-TmRequirement`, `New-TmTestCase` / `Update-TmTestCase` and
  `New-TmTestSet` / `Update-TmTestSet`.** The parameters are the web form's fields (`Name`,
  `Description`, `Labels`, plus `Version` for a test case and `EnableCoverage` for a test set).
  `Update-TmTestCase` also takes `-PreCondition` and `-PostCondition`, which the create request
  cannot carry. `Update-Tm*` sends only the fields that are given and differ from the current
  value, so an unchanged request sends nothing. `-Labels` replaces the object's labels and
  completes from the labels in use in the project. A comma in a label name is written as
  `` `, ``, as with `-Tags` on the Orchestrator cmdlets.
- **`Get-`, `New-`, `Update-`, `Move-` and `Remove-TmTestStep`** for manual test steps. A step
  has no name, so it is addressed by its test case and its position, `-OrderNo`, counted from 0;
  a negative value counts from the end (`-1` is the last step). `New-TmTestStep` appends unless
  `-OrderNo` is given. `Move-TmTestStep -TargetPosition 0`, `n-1`, `n+1` and `-1` are the web
  app's Move First, Up, Down and Last. `Remove-TmTestStep` resolves all its input against the
  steps as they were before the first delete, so piped positions do not shift onto the wrong
  steps. Steps are cached per test case and dropped as a whole when any of them changes. The
  write cmdlets always read the steps from the server before turning positions into steps, so a
  change made in the web app cannot make them act on the wrong one.
- **`Get-`, `Add-` and `Remove-TmTestSetTestCase` and `-TmRequirementTestCase`** assign test
  cases to a test set or a requirement, list them, and remove them. Test Manager allows
  duplicate names, so a name without wildcards must match exactly one item; no match or several
  matches is an error, rather than a guess. A wildcard selects every match. `Add` skips test
  cases that are already assigned, and `Remove` looks only among them. The table view groups by
  test set or requirement and shows each test case's `objKey`, the number the web app shows.
- **`-ExportCsv` on `Get-TmRequirement`, `Get-TmTestCase`, `Get-TmTestSet`, `Get-TmTestStep`,
  `Get-TmTestSetTestCase` and `Get-TmRequirementTestCase`.** The columns are the matching
  `New-Tm*` or `Add-Tm*` cmdlet's parameters, and `Path` and the names are wildcard-escaped. An
  object exported and imported again comes back identical, labels included; an empty description
  or version stays empty rather than becoming `""`. Labels are read with one request per object,
  only when exporting. An object whose labels cannot be read is reported and left out of the file.
  The export does not carry the linked automation, pre- and postconditions, or custom fields.
  - Import the test cases, test sets and requirements before the assignments, so that the names
    the assignments refer to exist in the target.
  - An assignment export warns when a test set, requirement or test case name is duplicated,
    because importing it would then fail.
- **`Get-TmProjectPermission` and `Get-TmProjectSetting` take `-Path` by position**, as
  `Get-TmConfiguration` and `Get-TmServerInfo` already did.
- `TmTestCase` and `TmTestSet` carry the fields of the API response they were missing (for a test
  case, `postCondition`, `hasLinkedAutomation`, `packageIdentifier` and twelve more).

### Fixed

- **Progress text hides only what the console would actually mis-size.** PowerShell before 7.7
  wraps the progress bar's closing `]` when the text holds a character that is one UTF-16 unit
  but two cells wide (PowerShell/PowerShell#21293, fixed in 7.7.0-preview.3). Characters outside
  the BMP, such as most emoji, were never affected and are no longer hidden. Wide BMP characters
  such as CJK are hidden only before 7.7. A few symbols that some hosts count wrong on every
  version (`°`, `×`, `…`, `※`, `⭐` and the like) are still hidden everywhere. The old list was
  also out of order for its binary search, so `※` could slip through.
- **`Copy-Item -Recurse` no longer skips triggers when it is run again into an existing folder.**
  The destination folder's process list could stay cached from an earlier run, for example one in
  which the processes could not be created because their packages were missing. The trigger stage
  looks up each trigger's process in that list, so every trigger was skipped with a warning even
  though the processes now existed. Copying a process now refreshes the destination's process
  list, and the cache cleared before a folder's entities are copied is the destination folder's
  own rather than its parent's.
- **Entities created by `Copy-Item -Recurse` show up at once in `Get-Orch*`.** Processes,
  triggers, API triggers, test sets, test set schedules and test data queues did not refresh the
  destination folder's cache after they were created, so `Get-OrchProcess` or `Get-OrchTrigger`
  on the destination returned the list from before the copy until the cache was cleared. The
  standalone `Copy-Orch*` cmdlets already refreshed it; `Copy-Item -Recurse` now does the same.
- **Copying action catalogs into a folder just created waits for it instead of failing.** The
  action catalog service learns of a new folder some seconds after Orchestrator creates it (2 to
  11 seconds, measured on Automation Cloud), and until then refuses it with `Folder does not exist
  or the user does not have access to the folder.` `Copy-Item -Recurse` creates the destination
  folder and reaches the action catalog stage within that window, so that stage could fail for a
  folder whose every other entity had been copied. Creating a catalog in the destination is now
  retried on that error for up to about 30 seconds (`-Verbose` says it is waiting), once per
  folder, so a folder that is truly inaccessible costs the wait only once. `Copy-OrchActionCatalog`
  into a new folder gets the same retry.
- **`Clear-OrchCache -Path Orch1:\ -Recurse` clears the folders too.** The drive-root form clears
  the tenant cache, and `-Recurse` and `-Depth` were silently ignored there, so the folders'
  caches survived. With either of them it now also clears the folders below. Without them,
  `Orch1:\` still clears the tenant cache only, and `Clear-OrchCache` with no path still clears
  the whole current drive.

## [1.22.0] - 2026-10-21

Two sets of fixes, from checking the licensing cmdlets against a tenant holding App Testing
licenses (`APPTESTNU`, `APPTESTDEVNU`, `IDU`, none of which the static bundle catalog lists: two
cmdlets could not name those bundles at all, and both failed silently when asked to), and from
rehearsing a user migration from a standalone Orchestrator to Automation Suite. 1.21.2 was
prepared but never published; its two `Copy-OrchQueueItem` fixes are included here.

### Added

- **`Get-PmUserLicense`, `Get-PmGroupLicense` and `Get-PmLicenseInventory` show what a bundle
  permits**, as an `Entitlements` column: the licensed units, for a user and a group the union
  over the bundles held, for the inventory per bundle. A bundle code does not say what it
  allows, and the two that matter most look alike — `APPTESTNU` grants `STDW` (Studio Web) while
  `APPTESTDEVNU` also grants `STD` and `STDPRO` (desktop Studio), which is the difference
  between Studio opening a workflow for editing and refusing to. Reading it used to mean
  fetching the contract, picking its `entitlements` entries of type `ubl`, base64-decoding each
  and reading the `lu` array out of the JSON inside. One request per organisation, off the
  cached contract, however many rows are printed. An empty list means the contract grants
  nothing for those bundles, not that the principal may do nothing — the bundle codes stay in
  their own column.
- **`Get-PmLicenseInventory` fills in each bundle's `name`.** The API returns it empty (measured
  again on 2026-10-16: `IDU`, `APPTESTNU` and `APPTESTDEVNU`, all three blank), which is why the
  code-to-name catalog exists; the bundle rows were the one place still showing it blank.
- **`Remove-PmLicensedGroup -Id`**, with a completer that shows which group each id belongs to.
  Deleting a group left its licensing record behind, and the record comes back with an empty
  name, so `-GroupName` could not reach it: `''` matched nothing and `*` matched every live
  group as well. The portal cannot remove one either — it lists the row as `N.A` with the delete
  button disabled. The `DELETE` itself works: the API accepts the id, and it was the portal's own
  UI holding the row. The completer says `(orphan: the group is gone)` for such a row, that one
  being the whole reason to reach for `-Id`.

### Fixed

- **`Add-PmUserLicense` resolves `-License` against the licenses the organisation actually
  holds.** It resolved against the static bundle catalog, which lists fifteen; the App Testing
  bundles are not among them, so `Add-PmUserLicense <user> APPTESTDEVNU` matched nothing,
  returned nothing, raised nothing and assigned nothing. Resolution now goes against
  `LicenseInventory.userLicensingBundles`, as `Add-PmGroupLicense` has always done. A name given
  in full that matches nothing is now an error naming what the organisation does have; a
  wildcard that matches nothing is still a filter that selected nothing, and still silent.
- **`Remove-PmGroupLicense` takes a raw bundle code.** It matched the catalog's friendly *name*
  only, making it the one cmdlet in the family that would not accept a code — `-License
  APPTESTDEVNU` removed nothing, silently — and no bundle outside the catalog could be removed
  at all. It now resolves against what the group holds, through the same helper
  `Remove-PmUserLicense` uses, so the two cannot drift apart. Removing something already absent
  stays a silent no-op.
- **`Remove-PmGroup` removes the group's licensing record with it** (on Automation Cloud and
  Automation Suite; a standalone Orchestrator keeps no licensing records). The record was left
  behind with the group's bundles still attached, and until `-Id` above nothing could delete it,
  so every `Remove-PmGroup` added a permanent row to `Get-PmGroupLicense`. It costs no licence (an
  orphan's bundle stays out of `allocated`, measured) but it accumulated. Removed after the
  group, not before: the reverse order would strip the licences off a group that still exists if
  the group delete then failed. A record that cannot be removed is a warning naming what is left
  and the command that finishes the job, not an error — by then the group is already gone.
- **Piping users into `Copy-PmUser`, `Update-PmUser`, `Remove-PmUser` and `Get-PmUser` works
  for users without an email.** The user-selecting parameter was `-Email` with the alias
  `-UserName`, and PowerShell binds a piped property to a parameter's own name before its
  aliases. A local user on Automation Suite / on-premises can have an empty email, so piping
  `Get-PmUser` into `Copy-PmUser` (or `Import-Csv` of a `Get-PmUser -ExportCsv` file) bound that
  empty email and failed with `Cannot bind argument to parameter 'Email' because it is an empty
  string` — measured on on-premises 23.4. The parameter is now `-UserName` with the alias
  `-Email`: a piped user binds its userName, which is never empty, and an object with only an
  `Email` property still binds through the alias. `-Email`, `-UserName` and the positional form
  all keep working, and the value is still matched against both the userName and the email.
- **Help: what migration does to passwords, and which scopes cmdlets need.** The Migration Guide
  and `Copy-OrchAsset` now say that a copied credential or secret asset, and a bucket password,
  hold the placeholder `!!!PLEASE UPDATE!!!` (an unattended robot password is left empty);
  before, they said only that passwords are not migrated. `Compare-OrchRole` listed `OR.Roles`,
  which does not exist (it needs `OR.Users`); `Set-OrchCredentialAsset`, `Set-OrchSecretAsset`
  and `Update-OrchUser -UR_CredentialStore` also need `OR.Settings.Read` to look up the
  credential store. Username/password drives were described as pre-21.4 only; they work on 22.4
  through 25.10.2.
- **`Copy-OrchQueueItem` reads the source queue in order of Id.** It read the New items 100 at a
  time with `$skip` in the list's default order, EndProcessing, which is empty on every New
  item, so the pages had no fixed order and a queue of more than 100 items could have items
  copied twice or not at all. An item leaving New during the copy also shifted the pages. Pages
  now follow `Id gt <last>`.
- **`Copy-OrchQueueItem` copies SpecificContent as it was added.** It copied the server's
  re-parsed dictionary, in which a date-time string comes back in UTC (`2026-10-15T10:00:00+09:00`
  became `2026-10-15T01:00:00Z`; seen on 20.10.16, 25.10.2 and Automation Suite 24.10.8). It now
  copies SpecificData, as `Get-OrchQueueItem -ExportCsv` does since 1.21.0.

## [1.21.1] - 2026-10-15

### Removed

- **`Import-OrchQueueItem -IncludeProcessedItems`**, added in 1.21.0. The name read as if the
  original status were carried over, but the rows are created as `New` (the API cannot create an
  item in another status), and re-queuing finished transactions is rare enough to be a deliberate
  edit: remove the `@Status` column from the exported file, or set a row's `@Status` to `New`,
  and import it. To keep the original status as data, rename the column (for example `@Status`
  to `OriginalStatus`) and it becomes an ordinary SpecificContent key.

### Fixed

- **`Import-OrchQueueItem` reads the `Deadline` and `Postpone` columns as the web does**, setting
  the item's due date and postpone date. They were stored as SpecificContent: the 1.21.0
  comparison with the web tried the names `DueDate` and `DeferDate`, which the web also stores as
  SpecificContent, and missed these two. Checked against the web: `YYYY-MM-DD`, `YYYY/MM/DD` or
  `YYYY MM DD`, optionally with ` HH:mm` or ` HH:mm:ss`, zero-padded, taken as UTC; `24:00` is the
  next day; a date that does not exist, an ISO 8601 value with `T`, single digits and surrounding
  spaces are a `Field Error`; an empty cell sets nothing; the header is case-sensitive.
- **`Get-OrchQueueItem -ExportCsv` writes the due and postpone dates as `Deadline` and
  `Postpone`** (UTC, `YYYY-MM-DD HH:mm:ss`) instead of the history columns `@DueDate` and
  `@DeferDate`, so items moved with `Import-OrchQueueItem` keep them. A moved item that was
  postponed used to become due at once.
- **`Get-OrchQueueItem -ExportCsv` no longer writes a CSV for a queue whose read failed part-way.**
  The error was reported, but the items read until then were still written, so the file looked
  complete while missing items. Now nothing is written for that queue, and a warning says to run
  the export for it again.

## [1.21.0] - 2026-10-15

`Import-OrchQueueItem` was checked against the Orchestrator web **Queues > Upload Items**: about 60
CSV files covering each case (`TestData/QueueItemUploadMatrix`) were uploaded through both, and
the items they created were compared. The changes below make the two agree, except where noted.

### Added

- **`Get-OrchQueueItem -ExportCsv` writes queue items to CSV, in any status**, one file per
  queue: a directory gets `<drive>_<folders>_<queue>.csv` per queue, a file name takes one
  queue. The first columns are the web Upload Items format (Reference, Priority, one column per
  SpecificContent key), so the file can be imported again; the item's history follows in
  columns whose names start with `@`: `@Id`, `@Status`, `@ProcessingExceptionReason`, `@Output`
  (JSON), `@Robot`, `@StartProcessing`, `@EndProcessing` and more. `-CsvEncoding` as on the other
  `-ExportCsv` cmdlets.
- **`Import-OrchQueueItem` reads such a file without queuing finished transactions again.** The
  `@` columns are not stored as SpecificContent, and only the rows whose `@Status` is New (or
  empty) are imported; a warning names the rows left out. `-IncludeProcessedItems` imports them
  too, as new items. The web Upload Items has no such guard: it queues every row and stores the
  `@` columns as SpecificContent.
- **`Import-OrchQueueItem -DynamicTyping`** does what the web's Dynamic typing check box does: an
  empty cell becomes null, `true`/`false`/`TRUE`/`FALSE` booleans, a decimal number a number
  (`007` → 7, `1.50` → 1.5; an integer beyond 2^53-1 stays a string), and a date-time such as
  `2026-10-15T10:00:00+09:00` the UTC string `2026-10-15T01:00:00Z`. A number or boolean in
  Reference is rewritten as on the web (`007` → `7`). Two web defects are not reproduced: the web
  stores an out-of-range date-time (month 13, day 32, hour 25) as `undefinedZ` and a date-time in
  Reference as the browser's local date string; the cmdlet keeps both as written.
- **`Import-OrchQueueItem` detects the delimiter** as the web does: comma, tab, `|` or `;`,
  whichever splits the first 10 rows into the most fields consistently, comma on a tie. A file
  separated by semicolons was read as one column before.

### Changed

- **`Import-OrchQueueItem` sends 1,000 rows per request.** The web sends a whole file as one
  request. For 15,000 rows (the maximum) that took 5.5 minutes on Automation Cloud, and the same
  request from the cmdlet once failed with a 500 after 6 minutes, with 10,903 of the items already
  created. Split, 15,000 rows took 5 minutes and all were created. `AllOrNothing` is still one
  request, so that it stays all-or-nothing, with a warning above 5,000 rows; `StopOnFirstFailure`
  stops after the request in which an item failed. The output is still one result per file, with
  `FailedQueueItem.Ordinal` counted from the first item sent. If a request fails, or Ctrl+C is
  pressed between requests, the error names the CSV rows already sent, the rows that may be
  partly imported and the rows not sent, after the failed items of the requests already sent.
- **A row with fewer fields than the header rejects the file**, as on the web, in
  `Import-OrchQueueItem` and `Import-OrchTestDataQueueItem`. The missing columns used to be left
  out of the item silently. `Import-OrchTestDataQueueItem` now also outputs the `CSVParseError`
  rows for malformed quotes and too many fields, and skips the file; it used to import the file
  without the rejected rows.
- **CSV error row numbers no longer shift after a rejected row.** Rows are numbered from the
  first data row, as the web numbers its field-count and Priority errors (its quote errors are
  one higher). A row rejected for its field count or its quotes used to take no number, so the
  errors after it named the row before the one at fault. An unterminated quote is now reported
  as `Quotes` / `Missing Quotes`, as on the web.
- **A repeated column name is renamed as on the web**: a second and third `Value` column become
  `Value_1` and `Value_2`, skipping names already used, and a second Reference or Priority column
  becomes an ordinary SpecificContent field such as `Reference_1`. The later column used to
  overwrite the earlier one.
- **`Import-OrchQueueItem` accepts a CSV with a single column.** The web rejects it with
  "Undetectable Delimiter"; this difference is kept on purpose and noted in the help.

### Fixed

- **A line break inside a quoted value is kept as written** in `Import-OrchQueueItem` and
  `Import-OrchTestDataQueueItem`. CRLF and a bare CR used to become LF.
- **`Import-OrchQueueItem` ignores spaces around a Priority value** (`" High "`), as the web does.
  It used to reject the file.
- **`Remove-OrchQueueItem -Id` with many ids no longer takes hours.** Each id not in the cache
  was looked up with a request of its own to get its RowVersion, so removing 15,000 items by id
  ran at about 1.5 items a second. The lookups now go 100 ids per request; an id that is not
  found is still reported.
- **A large `Import-OrchQueueItem` request no longer times out after 100 seconds.**
  `BulkAddQueueItems` can take the server minutes; the client gave up at 100 seconds while the
  server went on to create part of the items. It now waits up to 30 minutes.

## [1.20.0] - 2026-10-09

### Added

- **A user mapping CSV moves a tenant's users onto other users of the same tenant**, for a domain
  change or a switch of identity provider. `New-OrchUserMappingCsv Orch1: Orch1: map.csv
  -SourceDomain OLD -DestinationDomain NEW` maps the users and groups of OLD (`OLD\taro`,
  `taro@old.example`) onto the same names in NEW, filled where the directory knows them.
  `Copy-OrchUser` and `Copy-OrchFolderUser` take the CSV within one tenant and give the new users
  the old users' tenant roles, robot settings and folder assignments (`Copy-OrchFolderUser` with
  the same folder as source and destination; between two different folders the CSV only renames,
  and unmapped users are copied as they are). Nothing is removed from the old users, and a run
  can be repeated: a new user already in the tenant only gains the roles it lacks, and several
  old users mapped onto one new user give it the roles of all of them. The robots' Windows
  accounts are not copied, since Orchestrator allows one robot per Windows account and the old
  user still holds it: an unattended robot is left off (the warning gives the switch-over steps),
  and an attended robot's account and license type are left off while the attended permission is
  kept (with them the new user was refused, "There already exists a floating robot"). The
  warnings give the switch-over steps. Per-user asset values and trigger robots are
  left to `Find-OrchAccountReference`.
- **`Find-OrchAccountReference` finds where a Windows account is used**, for example before its
  password changes: users (sign-in, unattended robot credential, attended robot), classic robots,
  credential assets (global and per-user values), and one step further, the per-user asset
  values of a matched user and the triggers that run on its robot. A name without a domain
  matches `DOMAIN\name`, `name@domain` and `name` alike; wildcards are accepted. Rows that hold a
  password name the credential store, so "Orchestrator Database" marks a password to re-enter in
  Orchestrator.
- **`New-PmExternalApplication` registers an external application**, as the portal's Add
  Application page does: `-Name`, `-IsConfidential` (default true), `-ApplicationScope`,
  `-UserScope`, `-RedirectUri`. It returns the App ID and, for a confidential application, the App
  Secret, shown only then. Scope parameters take commas or spaces, and wildcards that expand
  against the organization's scopes of that kind (`GET /api/ExternalApiResource`); tab completion
  offers them. `-ApplicationScope` on a non-confidential application, a pattern matching nothing
  and an existing name are refused before anything is sent.
- **A drive whose confidential application has a user scope in its Scope says what to do.** Such a
  drive signs in with client credentials, which receive application scopes only, and Identity
  answers `invalid_request` "not allowed to access User scopes". The error now adds that the
  scopes must be application scopes, or the drive must sign in in the browser with a
  non-confidential application, and that `Test-PmExternalApplication` names them.
- **`Test-PmExternalApplication` checks the external applications you registered for other
  tools.** Name them with `-Name` (wildcards; each match gets a result) or `-AppId`. Without
  `-AppSecret` nothing is signed in and each registration is checked, so
  `Test-PmExternalApplication *` reviews the whole organization: no secret, every secret expired
  or expiring within 30 days, no scope, no redirect URL where a sign-in needs one. With
  `-AppSecret` it requests a token with client credentials, as a script using the application
  would (without `-Name`/`-AppId`, the drive's own confidential application), and returns whether one was
  issued, the scopes requested and granted, and **Problems**: no application with this App ID in
  the organization, a non-confidential application, every secret expired or the App Secret not
  matching, a scope registered as a user scope or not registered at all, a scope value too long.
  The token endpoint itself says only `invalid_client`, `invalid_scope`, or for a user scope
  `invalid_request` "not allowed to access User scopes" without naming it. `-Scope` takes commas
  or spaces and wildcards that expand against the application's own scopes; `-AppId` and `-Scope`
  complete (the application name is the tip). A successful request returns the token
  (**AccessToken**), to call the API with as the application would. Without `-AppSecret`, a
  non-confidential application is not signed in (it returns to the other tool's redirect URL);
  its registration is checked instead: user scopes and a redirect URL registered, the `-Scope`
  values registered as user scopes, `-RedirectUri` the registered one. The application's
  registration is read through the drive or another signed-in drive of the same organization; no
  other drive is signed in for it. The token is not stored on any drive.
- **`Wait-OrchJob` waits until jobs end, and `Start-OrchJob -Wait` starts and waits.** Jobs come
  from the pipeline (`Start-OrchJob`, `Get-OrchJob`), from `-Id` (several, separated by commas) or
  from `-BatchExecutionKey`. Each job is written, read again, as soon as it is Successful,
  Faulted, Stopped or Suspended (Suspended as for `Wait-Job`, so a job waiting on a person does not
  hold the caller). `-Timeout` (seconds, alias `-TimeoutSec`) reports the jobs still running as
  OperationTimeout errors and leaves them running. `Start-OrchJob -Wait` starts every matching job
  first and then waits for all of them, with the same output as piping to `Wait-OrchJob`. The
  state is read every 5 seconds, one request per folder for all its jobs. A job just created can
  be missing from Orchestrator's job list for a few seconds; the cmdlet reads such a job by its
  key, and looks for `-Id` / `-BatchExecutionKey` again for about 8 seconds before reporting it
  as not found; a batch counts as found once two searches 2 seconds apart return the same jobs,
  so jobs listed late are not left out. A folder whose jobs cannot be read stops being waited for,
  with an error, when the read is refused (401/403) or has failed 5 times in a row, so a wait
  without `-Timeout` cannot poll forever. For example, to stop a machine once its jobs have ended:
  `Get-OrchJob -Recurse -State Running,Pending | Where-Object HostMachineName -eq PC01 | Wait-OrchJob`.
- **`Measure-OrchLog` counts robot logs without fetching them.** It takes the filter parameters of
  `Get-OrchLog` (`-Last`, `-Level`, `-ProcessName`, `-Machine`, `-WindowsIdentity`, `-JobKey`,
  `-TimeStampAfter`/`-TimeStampBefore`, `-Recurse`) and returns each folder's path and count, the
  number of logs `Get-OrchLog` would return for the same arguments; a folder where nothing can
  match (the `-ProcessName`, `-Machine` or `-WindowsIdentity` is not there) shows 0, and a folder
  that cannot be read is an error for that folder alone. For sizing questions such as
  "how many logs does a day produce". It asks Orchestrator's GetTotalCount, so the count is not
  capped at the 10,000 that `@odata.count` reports when the logs are kept in Elasticsearch, as on
  Automation Cloud.
- **`Start-OrchJob` sets the job options of the web Start Job dialog.** `-Priority` (or
  `-SpecificPriorityValue`), `-StopStrategy`, `-StopProcessExpression` (seconds until the job is
  stopped), `-KillProcessExpression` (seconds after a soft stop until it is killed),
  `-AlertPendingExpression` and `-AlertRunningExpression` (seconds until an alert). The names are
  the StartProcessDto property names, as in `New-OrchTrigger`. A job started from a script can now
  carry a time limit without a disabled time trigger kept for the purpose. Below API version 15
  the three stop values are not sent (20.10 and 21.10 refuse the whole request with them), below
  16 the two alert values, and the cmdlet warns; below 14 the priority is sent as the Low /
  Normal / High bucket it falls in. The help of `New-OrchTrigger` and `Update-OrchTrigger` called
  the same four values cron expressions; it now says they are seconds.
- **The sign-in success page names the server.** Under "Connected", above the URL, it shows the
  edition (Automation Cloud, Automation Suite or Standalone Orchestrator) and, when the server
  reports them, its product version and API version, e.g. "Automation Cloud 26.3.0-s203.8780
  (API v20.0)". The anonymous `/api/Status/Version` request runs while you sign in in the browser,
  so it adds no wait in practice; the page waits at most 1.5 seconds for it, and a server without
  that endpoint (20.10) shows the edition alone. What it learns is kept: `Get-OrchProductVersion`
  and the ProductVersion column of `Get-OrchPSDrive` answer from it without another request, and
  signing in again uses the cached values instead of asking the server.
- **A sign-in refused because the Scope is too long now says so.** Identity limits the length of
  the scope value and answers a longer one with `invalid_request` "Invalid scope", although every
  scope in it exists and is granted to the application; the error used to advise checking the
  registration. It now names the drive, the length as sent (the Scope with Read/Write pairs
  collapsed to their parent, plus `offline_access`) and, for a measured server, its limit and how
  much to remove, and points to `Edit-OrchConfig`. Measured limits: 21.10.4 300, 22.10.1 and
  23.4.0 500, 24.10.0 750, 24.10.8, Automation Suite 24.10.11, 25.10.2 and Cloud 1250. The request
  is still sent as configured; the server decides. A confidential application's token request
  meets the same limit (21.10.4: 300) but is refused with a bare `invalid_scope`, the same answer as
  for a scope not granted, so its error adds the length note only when the Scope is longer than the
  server's limit (or, when the version is unknown, longer than 300).

### Changed

- **The API version no longer depends on the OR.Settings scope, and its mount-time warning is
  gone.** Right after sign-in UiPathOrch learned the version from GetActivitySettings, which needs
  OR.Settings, and warned at mount when the Scope lacked it. It now asks the anonymous
  `/api/Status/Version`, whose `api-supported-versions` header is the version and which needs no
  scope (the same request the sign-in page uses; its product version fills the cache as well).
  20.10, which has no such endpoint, still uses GetActivitySettings when the Scope allows it, and
  otherwise takes the version from the first response, as before. OR.Settings is now needed only
  by the cmdlets that read or change settings, calendars, credential stores and the license, like
  any other resource scope, so the configuration templates (all languages) and Getting Started no
  longer include `OR.Settings.Read` in their starting Scope, which is back to what UiPathOrch
  itself needs: `OR.Folders.Read OR.Users.Read`. Existing configuration files are not changed.
- **API triggers and Secret assets follow what each server's web UI offers.** `New-OrchApiTrigger`
  refuses a server below API 18: standalone 24.10 and 25.10 (API 17) accept the request, but their
  web UI has no API triggers and `Get-OrchApiTrigger` never listed them there, so the trigger it
  made could be neither seen nor removed. `Set-OrchSecretAsset` refuses below API 20, saying why,
  where the server answered only "assetDto must not be null" (standalone 24.10/25.10 and Automation
  Suite 24.10 have no Secret type), and `Copy-Item` skips Secret assets for such a destination with
  a warning.

- **`Get-OrchLicenseRuntime` and `Get-OrchLicenseNamedUser` no longer report robot types an older
  server doesn't have.** Without `-RobotType` they ask for every type UiPathOrch knows, and older
  servers reject the newer ones — up to six errors per call on 20.10, several on 21.10 to 23.4,
  and a server error for StudioPro runtimes on every standalone server. A type you did not name
  is now left out where it is known to be missing, and a server's "no such type" answer for it
  is verbose output. A type you name is always requested and its error shown, as before. To know
  the server's version each drive signs in first; a drive whose sign-in fails is reported once
  and left out, rather than signing in again for every robot type.

- **`Copy-Item` assigns a 20.10 local account to the same-named directory user of a later
  version.** Upgrading 20.10 turns each local account (type `User` or `Robot`) into a user of
  Identity's local directory, so copying a folder from 20.10 to a later server now assigns that
  `DirectoryUser` (or `DirectoryRobot`) instead of stopping at "does not have the User". Only
  when the destination has no local accounts at all; `-UserMappingCsv` still decides the name.

- **A re-sign-in after a 401 renews the token instead of opening the browser.** When a request
  was refused and the session signed in again, it went straight back to the interactive sign-in
  even though it held a refresh token. In a long script that meant a browser tab mid-run, and
  against a server that had just restarted, a three-minute wait on the local callback port per
  request — holding that port against every other PowerShell window signing in. The refresh
  token is tried first now; the browser opens only if it is refused.

- **`Get-OrchUserPrivilege` reports once per drive where privileges are unavailable.** Its
  endpoint exists on Automation Cloud only; on-premises servers and Automation Suite answer 404
  for every user and group, which printed one identical error per user. Off Automation Cloud the
  first user is asked alone, and a 404 there is reported once for the drive; on Cloud nothing is
  probed, so one user's 404 (a user removed from the directory meanwhile) stays that user's error.

### Fixed

- **`Copy-OrchFolderUser` with `-UserMappingCsv` no longer replaces the roles of a user already in
  the folder.** An assignment replaces the user's roles in the folder, so the copy merges in the
  roles already there — but it looked for the user under its source name. A user mapped to
  another name lost its existing roles in the destination folder; it is now found by its mapped
  name.
- **`Copy-OrchUser` warns when the unattended robot's password has to be set again.** The warning
  existed but was checked after the password had been cleared, so it never showed.
- **`Start-OrchJob` without `-JobsCount` starts one job on Orchestrator 20.10 to 22.10.** It sent
  no job count, which Automation Cloud and 24.10 take as one but 20.10, 21.10, 22.4 and 22.10
  refuse with "Invalid JobsCount". It now sends 1 unless told otherwise, as the web dialog does.
  An empty `JobsCount` or `SpecificPriorityValue` cell in a CSV piped in binds as 0, which is no
  valid count or priority, so 0 is taken as not given, as `New-OrchTrigger` does.
- **Piping a job or a task from a folder whose name contains `[` or `]` works.** `Wait-OrchJob`,
  `Stop-OrchJob`, `Resume-OrchJob`, `Restart-OrchJob`, `Set-OrchTask` and `Remove-OrchTask` resolved
  the piped object's folder as a wildcard path, so a folder such as `Finance [JP]` matched nothing
  and the object was skipped without an error. The path is now taken literally.
- **`Get-OrchLog -Machine` / `-WindowsIdentity` with a name that matches nothing returns no logs.**
  The condition used to be dropped instead, so a mistyped name returned every log of the folder.
  `-Machine` now looks the name up among the tenant's machines, not only those assigned to the
  folder: a folder's logs can come from a machine it is not assigned, such as a personal
  workspace machine, which could not be named before; its tab completion offers the folder's
  machines first, then the tenant's others. Where the drive cannot read the tenant's machines
  (no tenant machine rights), the name is looked up among the folder's machines, as before. One `-WindowsIdentity` value without wildcards now
  filters on the identity each log records (ignoring case), so it finds attended logs: through
  the robot's configured user name, which is "autogen\..." for an attended robot, it found none.
  A wildcard or several values still go through the robots' configured user names, because
  Orchestrator on Automation Cloud does not combine several identities in one query (an "or" of
  two counts nothing, an "in" is ignored). The same applies to `Measure-OrchLog`.
- **`Get-OrchLog` reads past 10,000 logs on Automation Cloud.** Where Orchestrator keeps the logs in
  Elasticsearch, a page whose position plus size reaches 10,000 is refused ("Depth of pagination is
  limited in Elasticsearch by the max_result_window index setting"), and `Get-OrchLog` then
  returned no logs at all for that folder, not even the first 10,000. It now reads in windows of
  9,000: each window starts again from the millisecond of the last log read, and the logs of that
  millisecond already returned are left out, so every log comes once and in order. Measured on
  Cloud: 37,445 logs of one folder, the count `Measure-OrchLog` gives, in 44 seconds; `-Skip` past
  10,000 and `-OrderAscending` work too. `-OrderBy Level` has no position to resume from and
  remains limited to 10,000.
- **A server error that passed through a background task is shown readably.** It used to read
  `One or more errors occurred. ({"message":"You are not authorized!",...})`, the raw response body
  inside the task wrapper's text; the wrapper is now looked through, so it reads `You are not
  authorized! You are not allowed to perform this operation.` Seen on `Get-ChildItem`, and it
  applies wherever such an error is reported.
- **`Get-ChildItem` says when the Scope is why folders cannot be listed.** A drive whose Scope has
  no OR.Folders scope signs in and is then refused every folder listing. The mount-time warning
  about it has long scrolled away by then, so a refused listing (401/403) on such a drive now ends
  with the cause and the fix: add OR.Folders.Read (or OR.Folders) with `Edit-OrchConfig`, then run
  `Import-OrchConfig`. `OR.Folders.Write` alone now counts as missing, in this note and in the
  mount-time warning (likewise `OR.Users.Write` for the personal-workspace warning): a token with
  only the Write scope is refused the folder listing (measured on 21.10.4), but any scope whose
  name began with "OR.Folders" used to silence both.
- **Platform Management list cmdlets report a server without the feature and carry on.**
  `Get-PmLicense`, `Get-PmUser`, `Get-PmGroup`, `Get-PmExternalApplication` and seven others
  stopped the whole command when one drive lacked the endpoint (a standalone server) or refused
  the request, so the drives after it were never read. That drive now gets an error and the
  others still answer. The "not available on this Orchestrator" message also names Automation
  Suite alongside Automation Cloud, where it used to say Automation Cloud only.

- **`Copy-Item` copies test data queues on standalone 24.10 and 25.10.** It skipped them, and their
  items, below API 18, but standalone 24.10 and 25.10.2 (API 17) have test data queues — the web UI
  shows them, and the other test-data-queue cmdlets already worked there. The copy now runs from
  API 17; 23.4 and earlier still don't have the feature.

- **`Enable-OrchLicenseRuntime` / `Disable-OrchLicenseRuntime` no longer stop at the first robot
  type a server lacks.** A failed listing for one type ended the whole command, so on an older
  server `-RobotType *` stopped at the first type it didn't have. Each type's failure is its own
  now, and types the server lacks are handled as in `Get-OrchLicenseRuntime`.

- **Two on-premises drives no longer share organization data.** Organization-level results
  (Platform Management users, groups, robot accounts, external applications, the product version,
  and the errors cached for them) are shared between drives of the same organization, and the
  organization was told apart by its partition id alone. Every on-premises install's default
  organization has the same partition id, so with two on-premises servers mounted, `Get-PmUser`
  on one listed the other server's users, `Get-OrchProductVersion` on 21.10 and 22.4 replayed the
  "not supported" error cached for 20.10, and `Copy-PmUser`, `Copy-PmGroup`,
  `Copy-PmRobotAccount`, `Copy-PmExternalApplication`, `Copy-PmUserPreference` and
  `Copy-PmNotificationSubscription` skipped every item between them as "same organization". An
  organization is now the server plus the partition id.

- **`Get-OrchFolderMachineAccountMapping` works on 22.10 and later.** It failed with "An error has
  occurred." for every folder with a machine on 22.10, 23.4, 24.10 and 25.10.2: the machine's
  robot mappings were read page by page, and that endpoint answers any `$skip` with a server
  error there. They are read in one request now.

- **`Get-OrchLibraryDependency` reads libraries whose version carries build metadata.** The
  library listing reports such a version as, say, `1.1.1+1385.220515020318.release.39f4e48`, but
  the download takes `1.1.1`, so the library failed with a 404. Downloads now drop the build
  metadata, which NuGet leaves out of a package's identity anyway; package downloads do the same.

- **`Get-PmNotificationSubscription` says when a server has no notification service**, as the
  other Platform Management cmdlets do, instead of "'<' is an invalid start of a value" on
  on-premises servers.

## [1.19.1] - 2026-10-07

### Changed

- **`Get-OrchProcessDetail` reads entry point paths from the listing.** `EntryPointPath` cost a
  request per package version, plus one for the folder's feed id, to ask the feed for the
  package's entry points. The process listing already carries each process's entry point with its
  path, from API 12, so a folder now costs its listing plus one detail request per process. The
  paths were checked against the feed's on Automation Cloud (API 20, 25 processes) and Automation
  Suite 24.10.8 (API 18, 5 processes) and were identical. The feed lookup remains for a process
  whose listing row lacks the path.

### Fixed

- **Triggers keep their robot assignment on on-premises servers.** 1.19.0 read whole triggers
  from the folder listing with `$expand=ExecutorRobots`. Automation Cloud fills that expansion;
  on-premises Orchestrator (measured on 20.10.16, 22.4.4 and 25.10.2) and Automation Suite
  24.10.11 accept it and return it empty. So on those servers `Get-OrchTriggerDetail` (and
  `Get-OrchTrigger -ExpandDetails`) showed no robots, `-ExportCsv` on either cmdlet wrote an empty
  `ExecutorRobots` column, and `Copy-Item` / `Copy-OrchTrigger` created the copy without its
  robots. The robots come from the trigger's own robot list again, one request per trigger as
  before 1.19.0, which withdraws 1.19.0's one-request-per-folder speed-up for these cmdlets; each
  folder is still printed as soon as its triggers are back.

- **`Update-OrchTrigger` no longer clears a trigger's robot assignment.** The update was built
  from the trigger listing, which carries no robots, and Orchestrator reads an update without
  them as "no robots" — so any update, even `-Enabled` alone, removed the robots that run the
  trigger. This had been so since 1.0.0. The current robots are now sent with every update that
  does not set `-ExecutorRobots` or `-MachineRobots`, and an `-ExecutorRobots` value equal to the
  current one (re-importing an exported row) is no longer taken as a change. If the current robots
  cannot be read, the trigger is not updated.

- **`Get-OrchTestSetDetail` prints each folder as it arrives.** Since 1.19.0 it reads a folder's
  whole answer from one listing, but it still went through the list-then-fetch pass built for one
  request per test set, which lists every folder before the first row goes out — so nothing
  appeared until the last folder had been read. Each folder's rows now go out as soon as its own
  listing is back, still in folder order and sorted by name within a folder.

- **20.10: exported trigger rows name their robots, and re-import.** 20.10 robots have an empty
  `Name`, so the `ExecutorRobots` column was empty there. The column now falls back to the robot's
  user name, and `-ExecutorRobots` matches either.

- **20.10: a trigger with a priority can be created or updated.** 20.10 rejects a trigger's
  1–100 priority value with "model must not be null". Below API 14 the value is now sent as its
  Low / Normal / High bucket, as process creation already did.

- **A 401 from a service other than Orchestrator no longer locks the drive.** When a request
  was still refused after a fresh token, the drive was marked as having broken credentials and
  every later command on it failed until `Import-OrchConfig`. That is right for Orchestrator,
  but other services on the same token can refuse a good one: on 20.10 Identity answers every
  `*-Pm*` call that way, so one `Get-PmRobotAccount` made the whole drive unusable. Only
  Orchestrator's own 401 locks the drive now; the other service's 401 still fails its command.

- **20.10: `Add-OrchFolderUser` assigns local accounts.** `-Type` now also takes `User` and
  `Robot`, the 20.10 local accounts that `Get-OrchFolderUser -ExportCsv` writes with those
  types. They are found in the tenant's user list and assigned by user id, so an exported
  folder-user CSV re-imports on 20.10 too; `-UserName` completes from that list for these types. Before, those types were rejected, and the directory
  search the other types use fails on 20.10.

- **20.10: `Copy-Item` copies folder users that are local accounts, and finds robots in the
  destination.** Local user and robot accounts were not copied to the destination folder, and
  looking up a destination robot called an API that 20.10 does not have.

- **Copying the same process a second time keeps its entry point.** `Copy-Item` and
  `Copy-OrchProcess` mapped the entry point to the destination's by rewriting `EntryPointId` on
  the cached source process rather than on a copy of it, so the destination's id stayed in the
  cache for the rest of the session. The next copy of that process looked the foreign id up in the
  source package, warned `source entry point id … not found`, and created the process without an
  entry point — which the server fills with the package's main workflow, so a process that runs
  any other entry point lost it. Reading the source afterwards, as `Get-OrchProcessDetail` does,
  showed the foreign id too. This only showed where the entry point ids differ between source and
  destination — across tenants, or between feeds — and had been there since the first release.

## [1.19.0] - 2026-10-05

### Added

- **`Get-OrchProcessDependency` answers "what does this process depend on" without the lookup
  work.** Orchestrator has no endpoint for a package's dependencies: they live in the `.nuspec`
  inside the `.nupkg`, which is why the web UI's "Explore package" downloads the whole package to
  show them. Asking it of a package would leave the caller to find out which version each folder
  deployed and which feed that folder reads, so the cmdlet starts from the process instead and
  resolves both. `-Dependency` takes wildcards, which is the point of the thing: a
  `-Recurse -Dependency 'UiPath.UIAutomation*'` sweep says which processes use that activity
  package, and at which version range.

- **`Get-OrchProcessWorkflow` lists the `.xaml` files in the package a process runs**, flagged
  with `IsEntryPoint` and `IsMain` — the file list the same "Explore package" dialog shows. Both
  come from `project.json` (`main`, `entryPoints[].filePath`), so no extra request. `-EntryPoint`
  narrows the rows to the published ones.

- **`Get-OrchPackageDependency` / `Get-OrchPackageWorkflow`** are the feed-side view of the same
  two questions, for a package that is not deployed anywhere or to compare versions.

- **`Get-OrchLibraryDependency`** asks the dependency question of a library. Without `-Version`
  it reads each library's latest version only: a library feed keeps every version ever
  published and each one is its own download, so `-Version *` makes that opt-in. Tenant feed
  only, the limit `Export-OrchLibrary` already has — the Libraries download endpoint takes no
  feedId.

  All four share one cache, keyed by **feed + package id + version**: the same id and version can
  hold different content in a folder's own feed and in the tenant feed, so those are two packages
  and two downloads — verified against a folder feed and the tenant feed holding the same
  `id:version`. Everything else is shared: one download serves every process in the tenant that
  runs that package version, and the dependency and workflow cmdlets read the same entry, so
  asking both questions costs one download. Only the two small lists are kept; the package bytes
  are discarded. Measured on a real tenant: 25 processes over 21 distinct packages took 4.1 s
  cold, and the second question over the same folder 0.007 s.

  The work is staged so the progress bar counts what costs something. Listing folders and
  processes runs in parallel because it is cheap; the downloads are deliberately sequential — one
  request at a time against the server. The packages not yet cached are counted before the first
  download starts, so an unexpectedly large sweep shows its size at once and can be cancelled,
  and each is then downloaded when the walk first reaches it, so rows appear while the rest are
  still downloading. Completion of `-Dependency` and `-Workflow` offers what the cache holds,
  filtered by what has been typed and by the command's own `-Name` / `-Id`; when the scope has
  not been read it says so and names the command that would fill it. It never downloads a package
  itself.

### Changed

- **`Remove-OrchPackage` names the processes that block a delete.** Orchestrator refuses with
  "Package is referred in active processes and cannot be deleted." and stops there; the
  refusal is now followed by `Referred by: Orch2:\Folder\Process` for every process pinned to
  that package version. The search covers the folder that owns the feed and its subtree — the
  whole tenant for the tenant feed — since only a process served by that feed can name the
  package. It recognises the refusal by Orchestrator's error code (1013), never by the message
  text, which is localized. When no process is found it says so, with the number of folders it
  could not list. `Get-OrchProcessDependency` is not the tool for this question: it reports what
  a package declares, not what runs it.

- **`Get-OrchTriggerDetail` reads a folder in one request.** It cost two requests per trigger
  plus the listing: the trigger detail and the separate robot-id function. The robots are a
  navigation property of the listing, and the expanded listing carries everything the detail
  endpoint did. Measured on 200 triggers in one folder: 401 requests and 25.6 s became 1 request
  and 0.32 s. `ExecutorRobots` now also carries each robot's `Name`, `MachineName` and
  `Description`, where it held bare ids. The expansion goes into the listing that
  `Get-OrchTrigger` and `Copy-OrchTrigger` share, so it was checked on an on-premises 20.10.16
  (API 11.1), Automation Suite 24.10.8 (API 18) and Automation Cloud (API 20).

- **`Get-OrchProcessDetail` stops asking for retention it already has, and caches the rest.**
  From API 19 the release detail already carries `RetentionAction`, `RetentionPeriod` and
  `RetentionBucketId`; the separate retention request is now made only when the detail lacked
  them, which is every server below 19. Measured on 212 processes on Automation Cloud: 47.8–51.3 s
  became 33.9 s. Retention is now cached as well, so a warm `-Recurse` over the same 212 went from
  14.1 s to 0.004 s. `Update-OrchProcess` clears that cache.

- **`Get-OrchTestSetDetail` fetches in parallel and caches.** The per-test-set call ran one at a
  time on the pipeline thread and was never cached. A warm re-run on Automation Suite 24.10.8 went
  from 0.88 s to 0.0025 s, and its progress bar now counts test sets rather than folders.

- **Rows from a parallel read appear as they arrive.** The worker pool behind the `Get-Orch*`
  cmdlets that read many folders or entities at once started its work in a scrambled order, so
  the item the output was waiting on could be among the last to start. On
  `Get-OrchProcessDetail -Recurse` over 212 releases in 28 folders, the first two folders' rows
  appeared at 8.5 s and 10.5 s and the other 200 all arrived in the last second of a 49 s run.
  Work now starts in output order, with the same limit of four concurrent requests.

- **`Copy-Item` copies folder users and test sets with fewer requests.** A folder user the
  destination tenant already has is assigned from the tenant's user list — one cached request for
  all of them — instead of a directory search each, which cost about a second per user. A
  folder's test sets are read in one listing instead of one request each.

- **Progress bars have a fixed label, with what varies inside the bar.** The label is a short
  noun for what is being processed — `Queues`, `Folder users` — and no longer carries the
  destination, which moved inside the bar between the count and the item name:
  `Calendars [3/4 Orch2:\ JapanHolidays]`. A label that held the destination was rewritten as the
  run moved between destinations, and the bar changed width and moved sideways as it went.
  Where several bars are shown at once they are nested under the one they belong to:
  `Copy-Item`'s per-entity bars sit under its folder bar, and `Copy-OrchPackage`,
  `Copy-OrchLibrary`, `Remove-OrchPackage`, `Remove-OrchLibrary`, `Get-OrchQueueItem` and
  `New-OrchUserMappingCsv` show a parent with its children under it.

  `Copy-Item`'s folder bar counts folders (`3/24`) rather than the stages of the folder in hand,
  and reads `<source folder> -> <folder being created>`. Its per-entity bars stay up for the
  folder and say `COMPLETED` when their stage is done; a stage with nothing to copy shows no bar.
  A bar whose total cannot be known shows the count alone, where thirteen `Copy-Orch*` cmdlets
  showed `5/2147483647` and sat at 0%.

### Fixed

- **One Ctrl+C stops `Copy-Item`.** It stopped the entity being copied and then began the next
  folder: the cancellation was caught as an ordinary per-folder failure, and the loop over a
  root-to-root copy's top-level folders did not check for it at all. The walk now stops, and the
  destination folder cache and the link report are still cleaned up when it does.

- **The Ctrl+C notice is printed once.** It was printed once for each cancel handler alive at
  the time, so `Import-OrchLibrary` printed it twice. `Import-OrchLibrary` and `Import-OrchPackage` also stopped reporting a cancellation as an
  extra per-file error on top of the real one; a request that only timed out is still a per-file
  error, and the remaining files still go through.

- **Grouped tables no longer clip later rows.** The table views group by `Path` and size their
  columns from the first rows they receive, and these cmdlets emitted one row at a time, so the
  first row of a folder set the widths for every longer value behind it. They now emit a folder's
  rows together: `Get-OrchAssetLink`, `Get-OrchBucketLink`, `Get-OrchQueueLink`,
  `Get-OrchApiTrigger`, `Get-OrchEventTrigger`, `Get-OrchTriggerDetail` and the five dependency
  and workflow cmdlets above.

- **`Get-OrchQueueItem`'s item bar shows progress.** Without `-First` its total was 2147483647,
  so it stayed at 0%; it now counts the items read, against `-First` when one is given.

- **The CSV guide says what an empty numeric cell does.** It said empty cells never overwrite
  existing values. That holds for text columns only: an empty numeric cell is read as 0, and for
  `Set-PmLicenseAllocation` 0 releases the allocation. The guide and the cmdlet's help now say so,
  and that the way to leave a numeric value alone is to delete the column.

## [1.18.0] - 2026-09-30

### Added

- **`Set-PmLicenseAllocation` allocates robot runtimes and consumable units to a tenant** —
  the tenant column of the Admin / Licenses page, until now read-only from PowerShell. Named
  parameters cover the common codes (`-AppTestRobot`, `-UnattendedRobot`, `-PlatformUnits`,
  `-ScreenPlayRuns`, `-TestHeals`, …); `-Products @{ CODE = qty }` reaches the rest. The API
  replaces a service's whole allocation — a code missing from a non-empty `products` array is set
  to 0 — so the cmdlet re-sends the tenant's current codes with the requested ones overlaid, and
  writes only the services whose codes change. A code it cannot place in a service is an error
  naming `-ServiceType`, never a guess.

- **`Get-PmLicenseProductAllocation` reports one tenant's allocation per product code**, including
  the codes at 0, with `-Tenant` and `-Code` filters. It is separate from `Get-PmLicenseInventory`
  because that cmdlet emits one org-level object carrying four more collections; a `-Tenant`
  switch on it would have returned that object with all but one of them null.

- **`Get-PmLicenseServiceAllocation` groups a tenant's licenses by the service that grants each
  code** — which codes travel together in one write — with `quantity`, `used`, `available` and
  `totalUnits`. Codes allocated 0 are omitted by the API; the cmdlet above is the full list.

- **`New-OrchMachine` / `Update-OrchMachine` can set every runtime slot the API models.** Only
  `-UnattendedSlots`, `-NonProductionSlots` and `-TestAutomationSlots` were writable, so the App
  Testing slot an App Test Robot license grants could be read but only set in the portal. Added
  `-AppTestSlots`, `-HeadlessSlots`, `-HostingSlots`, `-PerformanceTestSlots`, `-AgentSlots`,
  `-FunctionSlots`, `-AutomationCloudSlots` and `-AutomationCloudTestAutomationSlots`. An
  unspecified parameter never reaches the wire (PATCH plus `WhenWritingNull`), and the four newest
  are refused on an older server with a message naming the version — a 24.10.11 Automation Suite
  (API 18) answers `-AppTestSlots 1` with `machineDto must not be null`, which explains nothing.
  `AgentSlots` and `HeadlessSlots` stay unguarded: they have been sent to older servers unchanged
  since they were modelled.

### Changed

- **`Update-OrchMachine` explains a rejected payload beside the API's non-answer.** The error
  record still carries `machineDto must not be null` verbatim; a warning next to it lists the
  properties the request set and the server's API version. This stands in for a version gate on
  the older fields, which a probe proved unsafe: a 21.10.4 Orchestrator (API 13.0) accepts
  `AutomationType`, `TargetFramework` and `AutomationCloudSlots`, documented in `AddMachine` as
  v15, and rejects `MaintenanceWindow`, documented there as v13.

### Fixed

- **Drive-scoped warnings quote their target**, as the errors and most of the module already did.
  A drive name ends in a colon, so a bare target ran into the sentence's own: `local:\:
  -AppTestSlots requires ...`. Fixed in `Get-OrchBucket`, `Set-OrchRole`, `New-PmUser`,
  `Move-OrchFolderUser`, `New-OrchMachine`, `Update-OrchMachine`, `Copy-OrchMachine`,
  `Copy-OrchUser`, `New-OrchProcess`, `Get-OrchQueue`, `Remove-OrchQueueItem`, `Get-OrchProcess`,
  `Get-OrchTrigger`, `Copy-PmUser`, `Copy-PmGroup` and `Copy-PmRobotAccount`.

- **The `Pm*` license cmdlets' help denied that they work on Automation Suite.** Every page said
  "works only on UiPath Automation Cloud deployments", lumping Automation Suite in with a
  standalone Orchestrator. All of them read and write correctly against a 24.10.11 Automation
  Suite; a standalone Orchestrator (20.10.16, API 11.1) is the only deployment that cannot, and
  already says so. The pages now name the three deployments separately.

- **`Import-OrchPackage -Recurse` says once per folder what it was saying once per package.**
  `-Recurse` replays a tree that `Export-OrchPackage -Recurse` produced, so a directory in it is
  one of the source tenant's feed-owning folders and holds however many packages that folder had.
  When the matching folder on the destination is missing, or exists without a package feed of its
  own, the import skips the directory — and repeated the same warning for every `.nupkg` inside
  it, because the set that remembers an already-reported folder was being created fresh on each
  iteration and so was always empty. A folder with fifty packages produced fifty identical lines,
  burying the one fact worth reading. The set now lives across the loop, keyed by destination
  drive as well as source directory: the same local directory can be fine on one destination and
  not on another, and keying by directory alone would have silenced the second warning and
  skipped an import that should have gone through.

  The feed warning also now names the consequence and the way out, rather than only the
  FeedType it found. A destination folder without its own feed is usually one created without a
  package feed by mistake; importing into it anyway would put the directory's packages in the
  tenant feed and silently merge what was a separate feed on the source. The warning says that,
  and offers the two ways forward — re-create the folder with its own feed, or, if merging into
  the tenant feed is what you want, import that one directory with `-Path <drive>:\`.

- **`Update-OrchProcessVersion -Id` now honours a wildcard `-Version`.** `-Version` is declared
  `[SupportsWildcards]` and the help documents `-Id 573412 -Version 2.0.*` as "update to the latest
  version matching the pattern", but only the `-Name` parameter set ever resolved the pattern. The
  `-Id` path handed the string to the API verbatim, so Orchestrator was asked for a package version
  literally named `2.0.*`; the guard in front of it likewise compared the deployed version against
  that pattern as plain text and so never recognised a release that was already where it should be.
  Both parameter sets now resolve `-Version` the same way, through one helper, and pick the
  **newest** matching version — `2.0.*` moves the process to the highest 2.0.x even when a 2.1 or
  3.0 exists in the feed.

  That "newest" comes from the PackageVersions cache, which sorts a feed's versions ascending with
  `VersionComparer`; the resolver takes the last match. The dependency was implicit and easy to
  break by reordering at a call site, so it is now stated where the resolving happens.

  Two smaller things fell out of sharing the path. A version pattern that matches nothing is a
  skip in both parameter sets rather than a skip in one and an API error in the other, and it now
  says so under `-Verbose` instead of vanishing. And an empty `-Version` is treated as "latest",
  as the `-Name` path always did, rather than being resolved against a pattern that is not there.

- **"Is this process already on that version?" is now a comparison of version numbers, not of
  their spelling.** The wildcard in `-Version` is matched against the version text, as it must be,
  but the check that follows it — has this release already got what we are about to deploy — was
  comparing two strings that arrive from different endpoints. The deployed version comes from the
  Releases entity and the resolved one from the package feed, and the two do not always normalize
  a version the same way: `1.0.0` against `1.0.0.0`, or `1.0.7` against `1.0.07`, is one release
  written twice. A release already in place was therefore called stale and updated again, which is
  the no-op audit entry the guard exists to prevent. Both now go through `VersionComparer`, which
  compares the parsed fields; text the version grammar does not recognise still falls back to a
  string comparison, so two different unrecognised versions do not both collapse onto `0.0.0` and
  read as equal. `Update-OrchProcessVersion` and `Update-OrchProcess` apply the same rule when
  they drop the deployed version out of their `-Version` tab completion.

## [1.17.0] - 2026-09-09

With the August 3, 2026 Automation Cloud release, UiPath made OpenAPI 3.0 the Orchestrator API
description: `/orchestrator_/openapi/public.json` is now the default, and the Swagger 2.0 document
(`/swagger/v20.0/swagger.json`) is deprecated from that release and removed in September 2026
(Automation Suite: deprecated and removed in 2.2610). The OpenAPI document still describes Web
API 20.0, yet it differs from the October 2025 snapshot of the v20 swagger: a Json asset type, new
fields, four `GetByKey` lookups, the classic-robot endpoints gone, and the Test Automation API
marked deprecated. The module follows that document where the change is visible to it. Every change below leaves a drive
on Web API 11-19 doing exactly what it did before: the new fields are stripped before a write to
such a server, the new parameters are refused there with a message naming the version, and the
notices stay silent.

### Added

- **Json assets.** `Set-OrchAsset -ValueType Json` creates and updates the Json asset type the v20
  OpenAPI document introduced. `-Value` is the JSON text, checked for well-formedness before
  anything is sent, and travels in the new `JsonValue` property; the server echoes it in `Value`,
  so `Get-OrchAsset`, its CSV export and the CSV round-trip through `Set-OrchAsset` need nothing
  new. Per-user values take Json as well. On a drive below Web API v20 the type is refused with a
  message naming the drive and its version instead of the server's bare 400. `Copy-OrchAsset` and
  `Copy-Item` carry Json assets like any other; copying one to an older Orchestrator fails on the
  server side, as it must.
- **`Stop-OrchJob -BatchExecutionKey`** stops every job of one `Start-OrchJob` batch in a single
  request (`StopJobsRequest.batchExecutionKey`, v20). `-Force` kills instead of stopping, as with
  `-Id`. A drive below v20 refuses it.
- **`Get-OrchTaskAcrossFolder -JobKey`** narrows the cross-folder task list to the tasks one job
  raised (the endpoint's `jobId` query, v20). The value is the job's Key, the GUID a task records
  as `CreatorJobKey` / `WaitJobKey` and the one `Get-OrchLog -JobKey` already takes, so it is
  named and tab-completed like that parameter (the completer is now shared) rather than like the
  numeric `-JobId` of `Get-OrchJob`. A non-GUID is refused before the request; a drive below v20
  refuses the parameter.
- The entities gained the fields the v20 document added: `Machine.FunctionSlots` and
  `MachineSettings` (closing the long-standing TODO), `Release.RuntimeProfile` (Standard / Lite),
  `Job.FolderKey` / `TargetRuntime` / `CreatorUser`, the trigger's `BindingKey`,
  `Asset.ValueJsonSchema`, `AuditLog.UserIsActive`, `MachineRuntime.IsAutomationEdge`, the task's
  `ClaimedByUserId` / `TaskSchemaKey` / `FpsContext`, `UserEntity.Key` / `IsActive` and the bulk
  queue-item failure's `ErrorDetails`. A write to a server below v20 strips the writable ones, so
  a `DeepCopy`'d Cloud entity does not trip strict deserialization there.

### Changed

- **`Invoke-OrchApi -Uri` completion follows the OpenAPI document.**
  `Tools\Update-ApiEndpointCatalog.ps1` reads `OpenAPI 3.0\public.json` as the newest snapshot of
  the version it describes, in place of the swagger document of that version, and the embedded
  catalog was regenerated from it. The 14 endpoints the document adds (`GetByKey(identifier=)` on
  Jobs, Releases, Buckets and Users, `GetProcessVersion`, `/api/Assets/name/{name}/value`, the
  VideoRecording API, ...) are offered on v20 tenants; the 13 it dropped (the classic-robot
  `/odata/Robots({key})` family, `ToggleEnabledStatus`, `ConvertToFloating`, `DeleteBulk`,
  `GetUsernames`, `/odata/OrganizationUnits`, `GetRobotAsset(robotId=,assetName=)`) are no longer
  offered there and stay offered on v11-v19 drives, where they still exist.
- **User and test-set reads no longer `$expand` classic-folder navigations on v20.**
  `UserDto.OrganizationUnits` and `TestSetDto.Environment` are gone from the v20 document, the way
  `ReleaseDto.Environment` went before them (a 26.3 server already answers that `$expand` with
  400 "Could not find a property named 'Environment'"). Cloud still accepted both expands when
  this was written; the module stops asking ahead of the refusal. v20 has no classic folders, so
  nothing is lost; below v20 the requests are byte-for-byte what they were.
- **The Test* cmdlets say once per drive that Orchestrator has deprecated its Test Automation
  API.** The v20 document marks `/odata/TestSets`, `TestSetSchedules`, `TestSetExecutions`,
  `TestCaseExecutions` and `/api/TestAutomation/*` as deprecated in favour of Test Manager. The
  cmdlets and the test-set stages of `Copy-Item` keep working; the first Test* call on a v20+
  drive in a session warns with the FAQ link, and drives below v20 stay silent. `Clear-OrchCache`
  resets the notice.

## [1.16.1] - 2026-09-01

### Fixed

- **A flag the source Orchestrator is too old to have is no longer a difference.** An Orchestrator
  that predates a boolean field returns `null` for it; a newer one returns the field's default. A
  comparison across the two then reported every such field, as
  `RetryAbandonedItems: (null) => 'False'` on a queue that had in fact copied perfectly — reported
  from the same MSI-to-Automation-Suite migration as 1.16.0, where `RetryAbandonedItems` postdates
  the source. For a bool the two values mean the same thing, *not enabled*, so `null` is now
  compared as `false` across the whole `Compare-Orch*` family. `null` against **true** stays a
  difference: that is the feature switched on at one end and not the other.

  Bool only, deliberately. The same argument does not carry to a number — a null `Int32` against
  `0` may well mean "absent", but against `30`, a `RetentionPeriod` default, it does not, and
  telling those apart needs each field's own default rather than one rule. `-Property` remains the
  way to narrow a comparison that is noisy for some other reason.

## [1.16.0] - 2026-09-01

### Added

- **The whole `Compare-Orch*` family takes `-ExportCsv` (and `-CsvEncoding`), like the
  `Get-Orch*` family already did.** A comparison is the evidence a migration produced, and the
  documented way to keep it was to pipe the family's output into `Export-Csv` — which is exactly
  the pipeline that lost the `Differences` column (below) and added two columns holding nothing
  but a type name. Unlike a `Get-Orch*` export, whose columns are chosen to bind back into the
  `New-`/`Update-` partner, a comparison has no import partner: the six columns are the ones the
  console shows (`SideIndicator`, `Name`, `DifferenceName`, `Path`, `DifferencePath`,
  `Differences`), in the order the piped export already produced them, and values are written as
  they read rather than wildcard-escaped for re-binding. `ReferenceObject` / `DifferenceObject`
  are left out. Naming `-ExportCsv` a directory writes `Compared<Nouns>.csv` in it. The
  migration guide's verification sweep now uses the parameter instead of the pipe.

### Fixed

- **`Compare-Orch* | Export-Csv` wrote the type of the differences instead of the differences.**
  The `Differences` column arrived as
  ``System.Collections.Generic.List`1[UiPath.PowerShell.Entities.PropertyDifference]``, so the
  exported file recorded *which* entities differed and nothing about *how* — the one thing the
  console had just shown on screen, and most of the reason a verification pass gets exported at
  all. `Export-Csv` converts each property with `ToString()`, and a bare `List<T>` answers with
  its type name; the column now carries the same `Prop: 'ref' => 'diff'` text the console does,
  joined with `; `. Nothing else moves: the console view is rendered by its own format
  ScriptBlock, and `ConvertTo-Json` still emits the structured array. `ReferenceObject` /
  `DifferenceObject` are whole entities kept for downstream piping and still export as their type
  name — add `Select-Object -ExcludeProperty ReferenceObject, DifferenceObject` before the export
  if those two columns are in the way. Reported from an MSI-to-Automation-Suite migration.

- **`Remove-OrchAssetUserValue -WhatIf` showed only the first matching asset and stopped.** The
  confirmation loop ran per user value and answered a declined one with `return` — from inside the
  folder and asset loops, so it left the whole cmdlet. `ShouldProcess` is false for *every* call
  under `-WhatIf`, which made the preview end after the first asset: the one mode whose entire job
  is to show what a real run would do was showing a fraction of it, with nothing to say it had
  stopped. Under `-Confirm`, declining one value abandoned every asset still to come instead of
  skipping that value. The prompt is now per asset and continues to the next one, which is also
  the granularity the operation actually has: the removal is a single `PutAsset` rewriting that
  asset's whole `UserValues` list, so a per-value prompt was offering a choice it could not honour
  — declining one value removed it anyway along with the rest. The target lists every value being
  removed, so nothing the per-value lines showed is lost. It also no longer prints a bare
  separator for a value with no machine: `[me@example.com\]` is now `[me@example.com]`, with
  `user\machine` kept for the machine-scoped case.

- **An Orchestrator without API triggers no longer fails `Copy-Item` and `Get-OrchApiTrigger` with
  "Invalid request!".** On Automation Suite 24.10.11 the route answers
  `404 {"message":"Invalid request!","errorCode":1000}` in every folder, while its OData
  neighbours — `ProcessSchedules`, and `ApiTriggers` (event triggers) — answer 200 on the same
  token and folder; the web UI there offers only Time and Queue triggers, where Automation Cloud
  also has Event and API. So the tenant simply has no API triggers, and a `-Recurse` run was
  reporting one error per folder for a feature that does not exist, which under
  `$ErrorActionPreference = 'Stop'` aborts the caller — during a migration it reads as a failed
  copy. Both cmdlets now take that 404 as the answer, say so once per drive, and skip, the same
  shape 1.14.0 gave the discontinued Test Automation module; `Clear-OrchCache` re-checks. The
  version floor is left where it is and is now documented as unreliable rather than trusted: that
  instance reports `api-supported-versions` 18.0, which is exactly the floor it clears by one, so
  "18 has API triggers" is false — the same way 22.4.4 and 22.10.0 both report 15 and behave
  differently. A tenant that does have API triggers is untouched.

- **`Compare-OrchTrigger` no longer reports a queue trigger's cron as a difference.** A queue
  trigger fires on queue items and the web UI offers it no cron at all; `ProcessScheduleDto`
  carries `StartProcessCron` for it anyway, and the value there belongs to the *server*, not the
  caller. Measured on Automation Cloud 26.3: a queue trigger created with `13 7/29 * 1/1 * ? *`
  reads back `39 3/30 * * * ? *`, the next one `40 3/30 * * * ? *` — posting the DTO directly,
  bypassing `New-OrchTrigger`, is rewritten identically, so it is the server. A *time* trigger's
  cron survives untouched on that same server. It is version-dependent too: the same raw POST
  against Automation Suite 24.10.11 stored the posted value verbatim. So the two sides of a
  migration can hold values neither user chose and neither side can control — the reported case,
  `0 0/30 * 1/1 * ? *` at an MSI source against `33 20/30 * * * ? *` at an Automation Suite
  destination. (This is also why `Copy-Item` cannot fix it at the source: it already sends the
  cron — `StartProcessCron` is not among the fields it clears — and the destination overrides it.)
  The field is now read as absent on both sides for a queue trigger, leaving `QueueDefinitionName`
  to carry the real difference when only one side is one. A **time** trigger's cron is a setting
  someone chose and is compared exactly as before.

  Skipping it *silently* would be its own bug — an `==` row would assert an equality nothing
  checked, and `-Property StartProcessCron` over queue triggers would compare nothing and call it
  equal, which is precisely what the `-Property` filter already warns about for a mistyped name.
  So when the two crons actually differ the cmdlet says so: **one notice per run**, naming up to
  five triggers by path and counting the rest. By path, because with `-Recurse` a migration
  repeats one trigger name in every mirrored folder and counting by name would report one where
  several differ. When the two crons agree nothing is being withheld and nothing is said — unlike
  the secret-value notice in `Compare-OrchAsset`, which has to fire on presence alone because a
  secret is never returned and its drift is unknowable. Here both values are in hand.

- **`Compare-OrchTrigger` and `Compare-OrchProcess` no longer report a correctly copied priority
  as lost.** A destination trigger the web UI correctly showed as Low came back as
  `JobPriority: 'Low' => (null)`, on every trigger and process that had a specific priority.
  `JobPriority` (Low/Normal/High) and `SpecificPriorityValue` (1-100) are two views of one setting
  and the server will not take both — measured on Automation Suite 24.10, posting the name alone
  reads back the name *and* a filled-in value, posting the value alone reads back a null name (it
  is not derived), and posting both is refused with
  `400 [1009] Cannot set a specific priority value when a standard job priority setting is selected.`
  So a copy has to drop one of the pair, and it drops the name, keeping the value, which is the
  higher-resolution field: 47 has no name to be expressed as. The destination's null is therefore
  correct, and `JobPriority` is now compared as the name its value resolves to (`>= 61` High,
  `<= 30` Low, else Normal — the cut points Orchestrator itself uses when it has to express a
  specific value as one of the three buckets). `SpecificPriorityValue` is carried across unchanged
  and stays compared on its own, so a genuine priority change is still reported. Reported from the
  same migration.

## [1.15.2] - 2026-08-31

### Fixed

- **A trigger copied out of a *classic* folder keeps its "Execute the process X times" count
  too.** 1.15.1 stopped the count being reset for modern-to-modern copies but kept resetting it
  whenever the source folder was classic, on the untested assumption that a classic folder used
  `StartStrategy` for something else. Measured on standalone 21.10.4, it does not: the Execution
  Target radio writes the same field, Dynamic Allocation with X=1 reading back 1 and X=3 reading
  3, exactly as a modern folder does. The only classic-only value is `-1`, written by the "All
  Robots" option, which modern folders have no equivalent for. So the assumption had been dropping
  the count on precisely the classic-to-modern migrations it was meant to serve — an MSI source
  is where classic folders still live. The rule is now the measured one and no longer asks what
  kind of folder the trigger came from: a positive count is carried across unchanged, and only a
  value below 1 falls back to a single run, with a warning naming the trigger, since "All Robots"
  cannot be expressed at a modern destination. The `-StartStrategy` help on `New-OrchTrigger` /
  `Update-OrchTrigger`, which repeated the wrong claim, is corrected with it.

## [1.15.1] - 2026-08-31

### Fixed

- **A queue shared between folders could stay invisible in the destination for the rest of a
  `Copy-Item` session — taking its queue trigger with it.** Copying a folder tree, the first
  folder's pass looks for its shared queue's counterpart in every destination folder the queue is
  linked to, and caches what it finds there — usually nothing, since those folders have not been
  copied yet. Nothing invalidated that empty list afterwards: neither creating the queues on that
  folder's own pass (`Copy-Item`'s folder loop was the one create path that never cleared the
  destination list, unlike `Copy-OrchQueue` / `-OrchAsset` / `-OrchBucket`, which always have) nor
  sharing the queue into it. The folder then stayed empty in the module's view until the next
  `Clear-OrchCache`, with two consequences: `Get-OrchQueue` under-reported it — a migration test
  showed `\Shared` with none of its three queues while the web UI showed all three — and, worse,
  the trigger stage of that same run resolved its queue by name against that empty list, decided
  the queue did not exist, and skipped the trigger with a warning rather than an error, so the run
  looked successful while the migration was incomplete. Both paths now invalidate the destination
  folder's entity list (and the entity's link set) at the point of the change, as every other write
  path in the module already did. Assets and buckets had the same defect and are fixed with it; a
  verification run in the same session was affected too, since a destination entity hidden this way
  reads as reference-only (`<=`) in `Compare-Orch*`.

- **A copied trigger no longer comes out running once when the source said "Execute the process X
  times".** `Copy-Item` and `Copy-OrchTrigger` overwrote `StartStrategy` with 1 for every
  destination folder that is not classic, under the comment "What is StartStrategy exactly..". It
  is the job count the modern folder's web UI labels "Execute the process X times": measured on
  Automation Suite 24.10.11, a trigger set to 1 in the UI reads back `StartStrategy` 1 and one set
  to 3 reads 3, and writing 5 with `Update-OrchTrigger -StartStrategy 5` makes the UI say "5
  times". So the count was read from the source, carried all the way to the POST, and thrown away
  one line before it — every migrated trigger silently ran once. Reported from an MSI-to-
  Automation-Suite migration. The source value is now preserved; the reset survives only for a
  *classic* source folder, where the same field selects the execution target rather than a count
  and would otherwise arrive as a meaningless number. `New-OrchTrigger` / `Update-OrchTrigger`
  now document what the parameter actually sets.

## [1.15.0] - 2026-08-28

### Added

- **`"UseProxy": false` in a drive's `Proxy` block connects directly, ignoring whatever proxy the
  machine is configured with.** There was no way to say that before: `"Enabled": false` means "do
  not use the settings in this block", which leaves .NET free to fall back to the machine's proxy
  — and `"Enabled": false` is what the shipped configuration template contains, so nearly every
  user was inheriting a proxy their configuration never mentioned. Named for the handler property
  it sets, like the block's other keys; absent behaves as .NET's own default of `true`, so no
  existing configuration changes behaviour. `"UseProxy": false` takes precedence over `"Enabled"`,
  the more specific instruction winning.

### Security

- **The PKCE sign-in now sends and verifies `state`.** The loopback listener accepted any callback
  that carried a `code` and exchanged it. PKCE protects a code stolen *from* us from being used by
  someone else; it does nothing about someone else's code being delivered *into* our listener,
  which ends with the drive authenticated as them — the direction RFC 8252 §8.9 requires `state`
  for. The authorize request now carries a per-attempt random `state`, and a callback whose `state`
  is missing or different is refused *before* the token exchange, since exchanging first would
  already have put a token for the wrong principal in the session. The refusal explains the
  likeliest cause — another sign-in sharing the redirect port — rather than leading with an attack.
  Identity echoes `state` back and ignores it otherwise, so this is additive: the round trip is
  verified on standalone 24.10.0, Automation Cloud, and Automation Suite 24.10.11.

### Fixed

- **The sign-in page no longer says you are connected when the token exchange failed.** The
  browser callback exchanges the sign-in for a token; when that exchange fails the error is
  deliberately left for the caller to raise, but the page went on rendering the success card —
  announcing a connection that does not exist, with only a missing user-name row as a hint that
  anything was wrong. That page is the one signal an operator has at that moment and it pointed
  the wrong way: a customer reported "the browser says it connected" while PowerShell showed a
  connection error. The page now says the sign-in worked but the connection did not, and shows
  the underlying error — which, for the case this came from, names the proxy that could not be
  reached. Nothing about the error handling changes: PowerShell still raises it.

### Changed

- **A connection failure now names the proxy it went through, and where that proxy came from.**
  UiPathOrch only overrides proxy settings when a drive enables them; otherwise .NET's default
  applies, which is the machine's own proxy (`HTTPS_PROXY` / `HTTP_PROXY`, or Windows Internet
  Options). So every request can go through a proxy that the drive's configuration never mentions
  — and when it fails, the error named only an address it could not reach. Reported from the
  field as `Could not connect to 127.0.0.1:10000`, read — reasonably — as a port UiPathOrch wanted
  to listen on, when in fact it was a local proxy agent. The error now says which proxy was used
  and whether it came from the drive's `Proxy` block or from the machine. Both send paths carry
  it, because a proxy that cannot be reached usually fails during token acquisition, before any
  Orchestrator call — while the browser, using its own proxy handling, has already shown a
  completed sign-in.

  When the proxy was inherited rather than configured, the message also says how to refuse it —
  `"UseProxy": false` in the drive's `Proxy` block, and that `Edit-OrchConfig` opens the file —
  since the reader is standing in front of the message either way. A proxy the drive asked for
  gets no such suggestion: one that is meant to be used should be repaired, not bypassed.

  The sign-in page goes one step further and shows the `Proxy` block itself, which a console
  warning cannot carry. Naming the key is not enough for the reader who most needs it: a
  configuration written before `UseProxy` existed already *has* a `Proxy` block, so "set it in
  that block" leaves them hunting for a key that is not there.

- **Sign-in advisories now appear on the browser page when the sign-in opened a browser, and are
  no longer repeated on the console.** The console has only ever been the fallback channel — the
  place a warning lands when there is nowhere better. A non-confidential (PKCE) sign-in puts a
  browser page in front of the user at exactly the moment these notices apply, so that page now
  renders them, in the language it is already localized into. It is a real consumer of the queue:
  it clears it once the response is safely written, so what it showed is not said twice. Everything
  it cannot carry still goes to the console unchanged — drives that never open a browser (personal
  access token, confidential application), advisories queued after the page was written, and a page
  that failed to render. The two configuration notices (`IgnoreSslErrors`, logging enabled) are now
  also materialized before the page is built rather than by the first HTTP call, so whether the
  browser gets to show them no longer depends on call ordering.

  A notice with something to act on now leaves a one-line trace on the console after the page has
  carried the full text — it says what happened, what to do, and that the detail was on the page.
  The page is better for a person, but it is invisible to everything else: a scheduled run, a
  transcript, a session driven through an MCP server by an agent. Purely advisory notices (TLS,
  logging) are still said once, on the page alone. The Entra advisory's page form also drops the
  "[drive:]" opening, which the page has no use for — it is about one drive and already names it.

  URLs inside a notice are rendered as links on the page — the Entra advisory exists to send you
  somewhere, and the browser is the one surface where that can be a click. A notice ending in
  `<label>: <url>` becomes a link labelled `<label>` with the URL not shown, which is how the web
  banner's closing "Learn more" is meant to read; the console keeps the bare URL, having nothing
  to click. A URL in the middle of a sentence still shows itself, as the web banner does for the
  organization URL.

- **The Entra ID local-user advisory is now shown in the reader's language.** Its wording through
  the organization URL is taken from Orchestrator's own banner in each of the module's seven
  languages, so someone who has met it in the web UI recognizes it here; the sentence that follows
  — where to come back to and what to run — is ours. Romanian has no banner to copy, Orchestrator's
  web UI not offering that language, so its text is a translation of the same content. The closing
  "Learn more" is that language's own label. Languages outside the seven fall back to English, as
  the sign-in page already does.

- **The sign-in page keeps its card to a readable width.** It grew to fill the window, which the
  added notice made obvious: the card is now capped as a fraction of the viewport, with margins
  that scale with it, so a long advisory wraps into readable lines instead of one very long one.

- **The Entra ID local-user advisory is decided at sign-in, not two hops later.** The probe ran
  only inside folder enumeration, and its result was only drained by the *next* cmdlet — so it
  appeared after `Get-ChildItem` plus one more command, and a session that signed in and ran only
  `Get-Orch*` cmdlets never saw it at all. It is now decided in the sign-in callback, where the
  JWT already supplies everything except the organization's auth setting, and shown on the page
  the reader is looking at, with the organization URL as a link. The one extra request this costs
  is made only for a local user — the population the notice is for — and it is sent directly with
  the token the exchange just produced: the normal request path would call `EnsureAuthenticated`
  on a session that is mid-authentication and deadlock against the sign-in still in progress. It
  gives up after three seconds rather than hold the browser on an unanswered tab, and a failed or
  inconclusive probe leaves the gate open so the enumeration path still reports it exactly as
  before.

- **The Entra ID local-user advisory now carries the "Learn more" link the web banner ends with.**
  The notice is worded to match Orchestrator's own banner, verbatim through the organization URL,
  but it had been dropping the banner's closing link to the account documentation.

## [1.14.1] - 2026-08-27

### Changed

- **A destination tenant set to "Only host feed" no longer blocks a library copy up front.**
  `Copy-Item` and `Copy-OrchLibrary` read the destination's `Deployment.Libraries.FeedScope`
  before copying and, when it was `Host`, aborted with "Library copying is disabled because the
  library feed is set to 'Only host feed'". It refused a copy the server accepts: with the
  destination tenant on "Only host feed" the upload succeeds and the package lands in the *host*
  feed — confirmed by switching that tenant to "Only tenant feed" afterwards and finding its own
  feed still empty. Measured on standalone 24.10.0 (API 17) and again on Automation Suite 24.10.11
  (API 18), which behaves identically. The copy is now attempted and the server's answer stands;
  only when an upload actually fails and the destination is `Host`-scoped is the feed setting
  appended to the error as a likely cause. The old guard also returned out of the whole run on the
  first `Host`-scoped destination, so a copy to several destinations lost the ones that would have
  worked.

  One caveat is documented rather than pre-empted: the write is one-way. Both editions refuse a
  tenant-context delete of a host-feed package ("Package cannot be deleted. Deployment Settings may
  be invalid.", errorCode 1005), with or without an explicit feed id, so removing what you copied
  in needs host administration.

- **`Copy-Item -Recurse` now says when a folder's event triggers are being left behind.** Event
  triggers are carried by none of the copy stages and there is no `Copy-OrchEventTrigger`: an
  `ApiTrigger` points at an Integration Service connection whose id differs at the destination, and
  a connection cannot be created through an API at all — authorising one is interactive. The
  omission was silent, so a migration lost them with no error, no warning and no line in `-WhatIf`;
  the operator's first signal was a process that never started in the new tenant. A copy now warns
  once per folder with the count, and `-WhatIf` reports it too. Nothing about what is copied has
  changed. An Orchestrator that predates event triggers stays quiet.

### Fixed

- **`RateLimiter.Dispose` could leave an in-flight timer callback holding a disposed semaphore.**
  `Timer.Dispose()` returns immediately, so a `RefillRateLimitTokens` callback already running
  could reach `rateLimitSemaphore` after it had been disposed — an `ObjectDisposedException` on a
  thread-pool thread that nobody observes. Teardown now waits for the callback via
  `Timer.Dispose(WaitHandle)` before disposing the semaphore. Reached only at session teardown
  (`Remove-PSDrive`, `Import-OrchConfig` re-mount, process exit), and the wait is one callback long
  — a lock plus a `Release`.

- **`Get-OrchLibrary -HostFeed` / `Get-OrchLibraryVersion -HostFeed` went stale after a feed-scope
  change, and on one tenant configuration could have answered with the tenant feed.** The host
  feed id was memoized in a private field with no reset path, so `Clear-OrchCache` did not flush
  it: after changing a tenant's `Deployment.Libraries.FeedScope` within a single session,
  `-HostFeed` kept using the previous id and failed with "PackageFeed does not exist." (observed on
  24.10.0 switching a tenant from `Host` to `Tenant`). The id now reads through the `LibraryFeeds`
  per-tenant cache, which `Clear-OrchCache` does flush. Separately, a tenant scoped to "Only tenant
  feed" reports a single non-shared feed, which leaves the host feed id null — and null means "no
  feedId" to the underlying query, i.e. the tenant's own feed. That path now reports that the
  tenant has no host feed, and which setting controls it, instead of returning tenant-feed contents
  under the host-feed switch.

## [1.14.0] - 2026-08-24

### Fixed

- **Copying an entity shared between two top-level folders to another tenant lost the link and
  created two independent entities.** `Copy-Item` and `Copy-Orch{Asset,Queue,Bucket}` find the
  destination counterpart of a linked folder by rebasing its fully-qualified name around the folder
  being copied. The rebase looked for the deepest `/` boundary shared by the two names and treated
  "no boundary found" as "unrelated folders" — but two *top-level* folders share only the tenant
  root, whose fully-qualified name is `""` and therefore carries no `/`. Every link between
  root-level folders (the most common Orchestrator layout) was silently abandoned in both
  directions, and the entity was copied into each folder instead of being linked once. The tenant
  root is now treated as the common ancestor it is: `WalkUp` can reach it (returning `""`) and the
  rebase mirrors the source's absolute path onto the destination. Reproduced cloud-to-cloud before
  the fix — `Shared` / `Development` produced two assets with different ids, while `Dept#2` /
  `Dept#2\fuga` (parent and child, which took a different branch) linked correctly.

  Two subtree folders that meet only at the root now also rebase to the same absolute path instead
  of resolving to nothing; a same-drive copy that would resolve back to the source's own link folder
  is still refused by `FindDstFolders`' alias guard.

### Changed

- **A tenant whose Test Automation module has been discontinued no longer produces one error per
  folder during a copy.** Orchestrator can retire the module per account ("TestAutomation
  functionality has been discontinued in Orchestrator for your account. Please use Test Manager
  service."), after which every test-set and test-schedule read fails. `Copy-Item -Recurse` reported
  that once per folder — noise proportional to the tree, and enough to abort the caller under
  `$ErrorActionPreference = 'Stop'` even though the copy itself carries on. The first such response
  is now recognised: the copy warns once per drive, then skips the test-set and test-schedule stages
  for the rest of the session, and copies everything else as usual. `Clear-OrchCache` re-probes, so
  a tenant that regains the module does not need a new session. Detection matches the server's
  message because the response carries no machine-readable marker (its `errorCode` is 0); when it
  does not match, the previous per-folder error is what you get.

- **Removing an asset, queue, or bucket that is linked into other folders now says that it was
  only unlinked.** Measured on Cloud, for all three entity types and in both directions (removing
  from the folder the entity was created in, and from a folder it was linked into): a delete
  addressed to a folder removes that folder's share of the entity, and the entity — with its value,
  items, or files — survives in the remaining folders under the same id. It dies only with the last
  folder that holds it. That is Orchestrator's own semantics (the web UI offers "remove from folder"
  separately from "delete"), but `Remove-Orch{Asset,Queue,Bucket}` reported nothing, and the local
  view is empty afterwards, so the removal read as a delete while the entity was still live
  elsewhere — a credential asset, for instance. The cmdlets now warn, naming the folders that still
  hold it, under `-WhatIf` as well; the check costs one (cached) `GetFoldersFor*` call per removed
  entity, and the warnings throttle after five.

  The folder-deletion prompt said "permanently removes the folder and all of its contents", which is
  wrong for the same reason, and now states that shared entities remain in their other folders.
  Counting how many would survive is deliberately not done — that would cost one call per entity on
  a path that exists to avoid extra calls.

- **Copying a linked entity within one tenant now always creates an independent entity, and says
  so.** Reproducing a link is `Add-Orch{Asset,Queue,Bucket}Link`'s job: linking an existing entity
  into another folder is one call, whereas a copy that silently linked instead of copying gave no
  way to ask for a plain copy. `Copy-Item` / `Copy-Orch{Asset,Queue,Bucket}` therefore no longer
  link within a tenant (two drives mounted on the same tenant count as one), and warn that the copy
  is independent and which cmdlet shares the existing entity instead. The warning also appears
  under `-WhatIf`, where the verdict is already final.

- **A cross-tenant copy that could not reproduce a link now reports it.** Previously the copy fell
  back to creating an independent entity without a word, which is how the top-level bug above went
  unnoticed. The warning is deferred to the end of the run rather than raised at the miss: in a
  folder-tree copy the counterpart is often only filled by a *later* folder's pass, which then links
  the entity, so warning at the miss would cry wolf on a normal migration. Both warning kinds are
  throttled after five, like the per-user value drops.

## [1.13.0] - 2026-08-14

### Added

- **The configuration file location can now be changed**, so one set of drive definitions can live
  on a share and serve several machines. `UiPathOrchConfig.json` was fixed to the per-user module
  folder. The new `UIPATHORCH_CONFIG_PATH` environment variable relocates it — set it in `$PROFILE`
  or as a user / system variable, so it is in place before the module autoloads and mounts drives.
  `Import-OrchConfig -ConfigPath <path>` switches files inside a running session by setting the same
  variable for the current **process** only. Either the file or the folder holding it may be named;
  the path is read as a file first and as a folder containing `UiPathOrchConfig.json` only if no
  file is there. `Get-OrchConfigPath` reports the file in effect, and with `-Verbose` where the
  location came from. The module only ever reads this file, so a read-only share and concurrent use
  from several machines are both fine. See "Moving the configuration file" in the Getting Started
  guide.

  Once the location is overridden it is treated as shared rather than private: no template is
  created there, a parse error does not open the file in an editor, and a file that cannot be read
  mounts no drives rather than falling back to the default — silently connecting a different set of
  tenants because a share was briefly offline is worse than connecting none. For the same reason an
  unreadable `-ConfigPath` raises an error, not a warning, so `-ErrorAction Stop` stops. Reads at
  either location are bounded at 10 seconds, which also covers a default path redirected onto a UNC
  share by enterprise Folder Redirection.

  Note that the file holds credentials in plain text (`AppSecret`, `Password`, personal access
  tokens), protected only by the share's ACL, and that sharing one file between *people* shares
  those credentials — Orchestrator's audit trail then attributes everyone's actions to one identity.
  A file meant for several people should define only drives that authenticate interactively.

## [1.12.3] - 2026-08-12

### Added

- **`-TimeZoneId` now tab-completes on the trigger and machine cmdlets.** `New-OrchTrigger`,
  `Update-OrchTrigger` and `Update-OrchMachine` bind a Windows time-zone id (`Tokyo Standard
  Time`); their `-TimeZone` siblings have always completed display names, but the id parameters
  offered nothing. They now use the same completer as the test-set-schedule cmdlets, which matches
  on either the id or the display name, and — on Linux and macOS, where the OS zone database is
  IANA — falls back to an embedded Windows table so every suggestion is one Orchestrator will
  accept. These parameters are `DontShow`: that hides them from parameter-name completion but not
  from argument completion, so the suggestions appear as soon as the name is typed.

### Fixed

- **An OAuth error on the PKCE callback was indistinguishable from no callback at all.** RFC 6749
  lets Identity answer a failed authorize request by redirecting to the client's redirect_uri with
  `?error=…` instead of `?code=…`. The loopback listener only ever looked for `code`, so such a
  callback was ignored and the wait simply continued: the cmdlet blocked for the full three-minute
  PKCE timeout and then reported "no browser callback received", which is the opposite of what had
  happened. The error is now read off the callback and surfaced with its OAuth error code and the
  server's description — with scope-specific guidance for `invalid_scope` — and the browser gets a
  page saying so instead of hanging on a blank response. Callbacks carrying neither `code` nor
  `error` (favicon probes, stray requests) are still ignored, as before. Worth knowing: neither
  Automation Cloud nor on-premises 22.10 was observed to redirect errors back this way — both park
  the browser on an Identity error page instead — so this path is spec conformance for deployments
  that do redirect, not a cure for the timeout those two produce.

- **`Resolve-OrchAuthError` sent you to the wrong place for `unauthorized_client`.** On both
  Automation Cloud and on-premises 22.10, requesting an OAuth scope the external application has
  not been granted surfaces as `unauthorized_client`, not `invalid_scope`. That code had no branch
  of its own, so it fell through to the generic advice — "UiPathOrch cannot resolve this
  client-side, it is server-side at UiPath Identity", followed by a suggestion to hand the URL to
  Identity engineering. Both halves are wrong for the commonest cause: the problem is the drive's
  `Scope` and it is yours to fix. `unauthorized_client` now leads with that, and names the property
  that makes the failure so hard to place — Identity rejects the entire authorization request
  rather than the offending scope, and never says which entry it was, so one stray scope blocks
  sign-in with no clue as to why. `invalid_scope` gained the same explanation, and the generic
  branch now suggests checking `Scope` / `AppId` / `RedirectUrl` before proposing escalation.

## [1.12.2] - 2026-07-23

### Fixed

#### Diagnostic logging

Four independent defects in the drive's HTTP log, all of which cost you exactly the information
you turned logging on to get.

- **The on-premises bearer token was written to the log in plaintext.** The secret-redaction set
  was drawn from the OAuth2 / OIDC vocabulary (`access_token`, `refresh_token`, `client_secret`,
  `code`, `password`, …), which covers the token endpoint completely. The on-premises
  username/password flow (`POST /api/Account/Authenticate`) is not OAuth: it returns the access
  token inside ABP's response envelope under the key `result`, which nothing in that vocabulary
  matched — so on a drive with `Logging.Enabled` and `LoggingLevel` `Trace` or `Verbose`, a
  successful sign-in wrote the full bearer token to the log file verbatim. This contradicted the
  module's own guarantee that the `Authorization` header is masked and logs are therefore safe to
  share. Only that one auth endpoint is affected — Automation Cloud, Automation Suite, PKCE,
  confidential-app and PAT drives never had the token in the log. **If you have shared or
  archived logs from an on-premises username/password drive at Trace/Verbose, treat those tokens
  as exposed.**
- **A transient I/O error silently destroyed log entries.** The writer swallowed every exception
  from the file write and reported success to its caller, which then discarded the buffered
  entries regardless — so one momentary failure (a virus scanner holding the freshly created log
  file open is enough) lost those entries permanently, left the log file absent, and still
  reported `DroppedEntries = 0`. Because the failure was silent in Release builds, there was no
  trace of it anywhere. A failed write is now retried on the next write, and anything genuinely
  abandoned — an unwritable path, or a retention cap reached during a long outage — is counted in
  the statistics. Nothing leaves the writer unrecorded.
- **Log blocks could be written out of order.** Each block was handed to the thread pool and
  forgotten, so two API calls made one after the other on the same thread could be logged in
  either order and the sequence numbers (`#0001`, `#0002`, …) came out shuffled. Blocks are now
  written inline, in the order they were produced.
- **A log directory or file created on Linux/macOS was world-readable.** The config file has
  always been created `0600` because it holds credentials; the log paths never got the same
  treatment, so they inherited the process umask (commonly `0755` / `0644`). They hold the same
  class of secret — request and response bodies are recorded at Trace/Verbose and on every error,
  which is where a cmdlet submitting a credential lands. New log directories are now created
  `0700` and new log files `0600`.

#### Other

- **`Set-OrchBucketItem` reported an unsupported storage provider as "The method or operation is
  not implemented."** The pre-signed upload verb is chosen by the bucket's storage provider, so
  which branch you land on is a property of your tenant, not of anything you typed. The error now
  names the verb that was actually returned and states which uploads are supported. A provider
  that omitted the verb entirely produced a `NullReferenceException`; that now takes the same
  diagnosable path.
- **Throttled requests retried in lockstep.** The backoff after a `429` / `503` / `504` was a
  fixed 500 ms → 1 s → 2 s sequence with no random component. A `429` means several requests
  exceeded the limit at once, so they took it together and then all retried at the same instant,
  re-creating the burst that tripped the throttle and spending the whole retry budget on
  synchronized collisions — the shape produced by the `-Recurse` fan-outs. The delay is now spread
  by ±25%. A server-supplied `Retry-After` is still honoured exactly as sent.

### Changed

- **The log file is held open while a drive is actively logging, and released after 5 seconds
  without a write.** Writing through an already-open handle is ~460× cheaper than reopening the
  file for every entry (measured in the default log directory, which sits under a synced
  `Documents` folder), and it removes an entire background pipeline. While the handle is held,
  Windows refuses any open that declares `FileShare.Read` — which is the default for
  `Compress-Archive`, `Get-FileHash`, `Remove-Item` and `[IO.File]::ReadAllText`. PowerShell's own
  provider shares read/write, so `Get-Content`, `Get-Content -Wait`, `Select-String` and
  `Copy-Item` are unaffected. If you need to zip, hash or delete an active drive's log, pause for
  a few seconds or unmount the drive first. Writes made while something else holds the file are
  retained and written once it is free.
- **Log files created by earlier versions keep their existing permissions on Linux/macOS.** Only
  newly created paths get the owner-only mode; an operator who deliberately widened a log so a
  collection agent could read it is not overridden. Remove the old files, or `chmod` them by hand,
  if you want the tighter mode applied retroactively.

## [1.12.1] - 2026-07-17

### Fixed

#### Update cmdlets — only call the API when something actually changes

The `Update-Orch*` cmdlets are meant to diff the requested change against the current value
and skip the write when nothing differs, so a no-op request does not churn the audit log. That
field-level change detection was introduced in **v0.9.16.1**, but a family of fields bypassed it:
they flipped the dirty flag whenever the parameter was merely present, producing a full-record
update (with fresh timestamps) even when the value was unchanged. Reported for
`Update-OrchUser * -ES_StudioNotifyServer false`, which re-wrote every matched user whose
`StudioNotifyServer` was already `false`.

- **`Update-OrchUser`** now diffs the execution-settings (`-ES_*`), `-Roles`, unattended-robot
  (`-UR_*`), and `-UpdatePolicyType`/`-UpdatePolicyVersion` blocks against the current user, and
  only PUTs when at least one value truly changes. `-UR_Password` still always writes (the server
  returns it masked, so it cannot be compared). The change-detection logic was extracted to a pure,
  API-free core so it is fully unit-tested.
- **`Update-OrchBucket`, `Update-OrchProcess`, `Update-OrchQueue`** — `-Tags` compared as an
  unordered set instead of always writing.
- **`Update-OrchMachine`** — `-RobotUsers`, `-UpdatePolicyType`/`-UpdatePolicyVersion`, `-Tags`, and
  the `-Maintenance*` block now diff against the current machine (the maintenance block also no
  longer mutates the cached machine object in place).
- **`Update-OrchWebhook`** — `-Events` compared as an unordered set, and an empty `-Secret` no
  longer overwrites the stored secret with a blank value (an empty string means "leave it",
  matching the other write-only secrets such as `-Password`).
- **`Update-OrchApiTrigger`, `Update-OrchTrigger`** — `-MachineRobots`, `-ExecutorRobots`, and
  `-StopProcessDate` compared against the current trigger.
- **`Update-OrchProcessVersion`** — the `-Id` path now skips a release already on the requested (or
  latest) version, matching the `-Name` path.
- **`Update-OrchBusinessRule`** — no longer writes on every invocation; `-Description`/`-Tags` are
  diffed and a supplied `-Source` file still always writes.

Cmdlets that were already correct are unchanged, as are genuinely non-diffable write-only secrets
(`-Password`, `-AdditionalConfiguration`).

Each cmdlet's change decision was extracted into a pure, API-free core (`Compute*Update` /
`ShouldUpdateRelease*`), and every parameter that can land in the request payload now has a
unit test asserting both directions — the current value is a no-op, a different value writes —
so the "only write on a real change" guarantee is verified per field without a live Orchestrator.

#### Platform Management

- **Every partition-scoped `Pm*` operation failed with `InvalidPartition` on a newer Automation
  Cloud org** — `Get-PmGroup`, `New-PmUser`, `Copy-PmUser`, … (`Get-PmUser` still worked, which
  reads through the portal instead). The Cloud identity API wants the org-scoped route
  (`https://{host}/{org}/identity_` — the Cloud admin console itself calls
  `/{partitionGlobalId}/identity_`); older orgs also accept the host-level `/identity_`, which is
  why this went unnoticed. The config auto-generates a *host-level* `IdentityUrl` — required for
  the PKCE authorize endpoint, whose org-scoping caused the errorCode=219 regression fixed in
  1.4.2 — and that value also clobbered the session's identity **API** base. On Cloud the API base
  now stays org-scoped when the `IdentityUrl` is the auto-generated default; an explicitly pinned
  Identity Server still wins, and Automation Suite / on-premises / the authorize endpoint are
  unchanged. Verified live: an affected org went from every PM write failing to reads and
  creates succeeding; an older org behaves identically before and after.
- **`New-PmUser -UserName <name>` with a bare non-address name could not create a user.** The
  value was copied into the email field (backward compatibility with the old single parameter,
  whose values were addresses), and the server rejected it with `The field Email is invalid` — so
  the userName-only local user, which is the Automation Suite / on-premises model, could not be
  created by this cmdlet at all. A non-address `-UserName` alone now sends an **empty** email
  (BulkCreate accepts it; verified on-prem 25.10.2 and Automation Cloud). Email-shaped values keep
  the historical `userName == email` default, so nothing that used to work changes. On Automation
  Cloud the same call warns that the account cannot sign in until an email is added
  (`Update-PmUser -NewEmail`).
- **`Remove-PmUser` silently removed nothing when the pattern only matched a userName.** It
  filtered candidates on the email alone, so a userName that differs from the email — or a
  userName-only account with no email at all — never matched and the cmdlet reported nothing. It
  now matches on either the userName or the email, completing the rule `Get-PmUser` /
  `Update-PmUser` / `Copy-PmUser` already follow, and the progress bar labels email-less users by
  their userName.

## [1.12.0] - 2026-07-17

Local users whose userName differs from — or is absent alongside — an email now migrate and
manage correctly across editions.

### Added

#### Users

- **`Copy-PmUser` preserves a local user's source userName on Automation Suite / on-premises,
  instead of overwriting it with the email.** These editions identify a local user by its userName
  (which may differ from, or exist without, an email), so a cross-org copy now recreates the user
  under its own userName. Automation Cloud keeps the historical email-as-userName because Cloud
  signs users in by email. A `-UserMappingCsv` entry still overrides either default, and — matching
  the sibling copy cmdlets — its lookup column is now the **source userName** (older email-keyed
  sheets still work: userName is tried first, then email).
- **`Copy-PmUser` migrates email-less local users to Automation Suite / on-premises instead of
  silently skipping them.** On those editions the userName is the identifier and the email is
  optional, so a userName-only user is recreated as-is. For an Automation Cloud destination such a
  user is still skipped — Cloud sign-in is by email, so an account without one could not sign in —
  now with an actionable warning naming how to give it an email.
- **`New-PmUser` accepts a `-UserName` distinct from `-Email`.** Supplying both lets a local user
  keep a userName that differs from its email on Automation Suite / on-premises. Either parameter
  alone still yields `userName == email` (backward compatible with the former `-Email`/`-UserName`
  single-parameter behaviour); on Automation Cloud the email remains the identifier.
- **`Update-PmUser -NewEmail` changes or adds a user's email.** `-Email`/`-UserName` selects the
  user and `-NewEmail` sets the new address — an email can be added to a userName-only account
  (verified on Automation Suite / on-premises v13–v17). Because a single address is set, the
  selection must resolve to exactly one user.
- **`Get-PmUser -ExportCsv` now writes a `UserName` column** so a userName that differs from the
  email survives an export/import round trip.
- **`-UserName` (alias of `-Email`) now matches on either the userName or the email** across
  `Get-PmUser`, `Update-PmUser` and `Copy-PmUser`, so a userName that differs from the email — or a
  userName-only account — still resolves. As before, no `-Email`/`-UserName` matches no user (a
  no-op), not all users.

#### API

- **`Invoke-OrchApi` refuses a `-Uri` that still carries a placeholder it cannot fill.** The drive
  supplies `{partitionGlobalId}` and `{projectId}` from its context; any other path placeholder —
  `{token}`, `{id}`, `{objectType}`, … — is a value only the caller has, and sent literally would
  only come back a 404. Such a URI is now refused before the request goes out, listing the
  placeholders to fill (generalizing the existing `{projectId}`-only guard). The `-Uri` completion
  tooltip flags the same manual ids (`fill {token} in yourself`).

### Fixed

#### Users

- **`Copy-PmUser -UserMappingCsv` reported a generic "Error reading the CSV file" that hid the real
  cause.** A malformed sheet — most often the wrong header (the CSV needs a `SourceUserName`
  column) — now surfaces the underlying reason so the fix is obvious.

### Changed

#### Documentation

- **The migration guide (`docs/50-MigrationGuide.md`) was restructured** around a choose-your-path
  selector and an identity-scenario matrix (source × destination directory integration), and
  documents the local-user handling above — including the AD-integrated-source → AD-less-destination
  (directory → local) recreation procedure.

## [1.11.7] - 2026-07-14

### Added

#### API

- **`Invoke-OrchApi -Uri` now tab-completes the known API endpoints.** The candidates come from
  an embedded catalog generated from UiPath's swagger corpus (`Tools\Update-ApiEndpointCatalog.ps1`):
  Orchestrator, Identity, Portal, Test Manager, Document Understanding and AI Center — 873 endpoints,
  each with its HTTP verbs and summary in the completion tooltip.
  - **Version-aware.** Orchestrator endpoints are tagged with the Web API version range they appear
    in across the v11-v20 swagger documents, and filtered against the target tenant's `ApiVersion`
    (the `api-supported-versions` header the drive already learned), so an old on-prem tenant is
    never offered an endpoint it doesn't have. Endpoints still current in the newest known version
    stay visible on tenants newer than the catalog.
  - **Context-aware.** The ids the drive context knows are substituted into the completed URI:
    `{partitionGlobalId}` (`/api/Group/{partitionGlobalId}`, `/api/auditLog/{partitionGlobalId}`, ...)
    and, on a Document Understanding or Test Manager drive, `{projectId}` — the project the location
    points at (`/testmanager_/api/v2/{projectId}/testcases` completes with that project's id). The
    context comes from the drive named by `-Path`, or from the current location when `-Path` is
    absent. A project id is only ever substituted into a path of **its own service**: a Test Manager
    location says nothing about which DU project is meant, so a `/du_` path keeps its placeholder.
  - **An id the context can't supply stays a `{placeholder}`, and the tooltip says how to fill it.**
    From a UiPathOrch drive, `/testmanager_/api/v2/{projectId}/...` completes with the tooltip
    `{projectId}: fills in from a Test Manager project — cd Orch1Tm:\<project>, or pass -Path
    Orch1Tm:\<project>`, naming the DU/TM drive actually mounted for that tenant. The endpoint stays
    discoverable instead of being hidden, and the completion carries its own remedy. Running such a
    URI without resolving it is refused with the same guidance rather than sent as a literal
    `{projectId}` (which would come back a 404). Completion still never triggers a sign-in.
  - `-Identity` / `-Portal` select their own endpoint sets, `-Method` narrows to the endpoints
    serving that verb, and the usual wildcard convention applies (`*du*`<kbd>Ctrl+Space</kbd>).

- **`Invoke-OrchApi` now runs from a Document Understanding or Test Manager drive.** It used to
  require a UiPathOrch drive and fail with "the current location is not on a UiPathOrch drive".
  A DU/TM drive is a view onto the same tenant, so the call now runs against its parent
  Orchestrator drive's auth and base URLs, with the project the location points at supplying
  `{projectId}` — `cd Orch1Tm:\MyProject` then
  `Invoke-OrchApi -Uri '/testmanager_/api/v2/{projectId}/testcases'` works, as does any
  Orchestrator, Identity or Portal endpoint from that same location. Placeholders are filled by
  the cmdlet as well as by tab completion, so a template pasted from the swagger docs runs as-is.
  DU/TM drives have no Orchestrator folders, so no `X-UIPATH-OrganizationUnitId` header is sent.

### Fixed

#### Users

- **`Enable-OrchUserAttended`, `Disable-OrchUserAttended`, `Enable-OrchPersonalWorkspace` and
  `Disable-OrchPersonalWorkspace` could not be invoked at all.** Every call failed with
  `Multiple ambiguous overloads found for ".ctor" and the argument count: "1"`, tab completion on
  their `-UserName` / `-Path` fell back to file-system paths, and `Get-Help` on them failed. These
  four are PowerShell functions rather than compiled cmdlets, and their
  `[ArgumentCompleter([...])]` attributes still named a completer shape that no longer exists —
  `[UiPath.PowerShell.Completer.DriveCompleter[UiPath.PowerShell.Positional.UserName]]`, whose type
  argument refers to a type that was removed and whose completers are not generic. A C# cmdlet's
  `typeof(...)` would have failed to compile; a PowerShell type literal is only resolved at run
  time, so the break shipped silently. The attributes now name the real, non-generic completers, and
  a unit test (`FunctionCompleterAttributeTests`) checks every completer named by a shipped function
  against the assembly so this cannot happen again.

#### Licensing

- **`Get-PmGroupLicense -ExportCsv` produced a CSV that could not be re-imported.** A dangling
  license allocation — a group deleted from the directory that still holds a bundle — comes back
  with an empty name and `orphan = true`, and was exported as a row with an EMPTY `GroupName`.
  `Add-PmGroupLicense` then refused the whole file (`Cannot bind argument to parameter 'GroupName'
  because it is an empty string`), so ONE such allocation broke the export→import round trip the
  cmdlet pair exists for. Orphans are now left out of the export, matching what
  `Get-PmLicensedUser` already did for users; they are still emitted as objects (with `orphan`),
  so nothing is hidden from `Get-PmGroupLicense` itself.

#### Providers

- **`New-PSDrive -PSProvider UiPathOrchDu` / `UiPathOrchTm` crashed** with
  `Unable to cast object of type 'System.Management.Automation.PSDriveInfo'`. The engine hands the
  provider a plain `PSDriveInfo` — it cannot construct the module's typed drive — and the provider
  cast it unconditionally, so the config file was the ONLY way a DU/TM drive could ever exist. The
  provider now builds the typed drive itself (as the UiPathOrch provider already did for its own),
  appending the service segment (`/du_`, `/testmanager_`) to the root if the caller didn't.

- **A DU/TM drive now links to its parent Orchestrator drive regardless of provider load order.**
  Each provider mounts its own drives from the config file and the order PowerShell initializes the
  providers in is not controllable, so the parent may not exist yet when the shadow drive is created.
  The parent is therefore resolved by name on first USE, and the drive's caches — which reach the
  parent only through deferred lambdas — are built at construction rather than when the parent is
  attached. A shadow drive whose parent is genuinely absent now says so (`'Orch1Tm:' has no parent
  UiPathOrch drive...`) instead of throwing a NullReferenceException.

#### Help

- **`New-PmRobotAccount` / `Set-PmRobotAccount` help documented a `-UserName` parameter that does
  not exist and omitted the real one, `-Name`** (`UserName` is an alias of it). Also filled in four
  parameters that were missing from their help entirely: `-Recurse` and `-Depth` on
  `Add-OrchAssetLink`, `-OrderDescending` on `Get-OrchUserSession` (whose `-OrderBy` still claimed
  results are always ascending), and `-CalendarName` on `New-OrchTestSetSchedule`.
  `PlatyPS\Test-Help.ps1` now validates cleanly across all 321 files.

- **`PlatyPS\Test-Help.ps1` no longer demands help for `DontShow` parameters.** They are hidden from
  help and tab completion on purpose (the deprecated `GroupName0..GroupName9` CSV columns
  `New-`/`Set-PmRobotAccount` still accept), but PowerShell still lists them, so the validator
  reported all ten of them, per cmdlet, as undocumented. They are now neutral: documenting one is
  fine, and so is not documenting one.

#### Providers

- **Tab completion on a Document Understanding or Test Manager drive offered unusable paths.**
  `cd `<kbd>Ctrl+Space</kbd> at `Orch1Du:\` completed to `.\Orch1Du:\MyProject` (a `.\` prefix
  glued onto the full drive-qualified path) instead of `.\MyProject`. The DU/TM providers adopted
  `GetParentPath`'s drive-root re-rooting (`Orch1Du:` -> `Orch1Du:\`, which `PSParentPath` and the
  `dir` "Directory:" header need) without the relativization that has to accompany it: the base
  `NavigationCmdletProvider` relativizes by walking up parents and comparing against the *trimmed*
  base `Orch1Du:`, never matches the re-rooted parent, and gives up — handing back the path
  unrelativized. `OrchProvider` already carried the compensating string-prefix branch; that logic
  now lives in one shared place (`PathTools.RelativizeFromDriveRoot`) that all three providers call,
  so the halves cannot drift apart again.

## [1.11.6] - 2026-07-09

### Changed

#### Assets

- **`Set-OrchCredentialAsset` now warns instead of silently skipping when a new credential
  asset is requested without a password** — a credential asset cannot exist without a secret
  (a password, or an `ExternalName` that references a credential store), so a create request
  that supplies neither used to be dropped with no output at all. It now emits a warning
  (`Skipped '<name>': creating a new credential asset requires a password.`) and skips the row,
  which also surfaces a mistyped or since-deleted asset name in a bulk-update CSV — those fall
  through to the create path with the password column masked (empty). Updating an *existing*
  credential is unchanged: omitting the password preserves the stored one, and changing the
  username without a password is still rejected server-side (`errorCode 1500`).

### Fixed

#### Assets

- **Per-user asset values now honor folder access through directory groups / tenant roles.**
  `Set-OrchAsset`, `Set-OrchCredentialAsset`, `Set-OrchSecretAsset` and `Copy-OrchAsset` used to
  require the `-UserName` account to be **directly** assigned to the target folder — rejecting
  `-UserName` as "not assigned" (or dropping the copied per-user value) whenever the account only
  reached the folder through an assigned `DirectoryGroup` or a tenant role. The client-side
  folder-scope preflight has been removed: the cmdlets now resolve `-UserName` against the tenant
  user list and let Orchestrator decide. Direct PUT probes against cloud Orchestrator and on-prem
  22.10.1 confirmed the server accepts a per-user value for any existing tenant user regardless of
  direct folder assignment, and rejects a genuinely-invalid user atomically (HTTP 400) without the
  silent value-drop / Global-Value wipe the preflight was originally built to avoid. A directory
  user who is not yet a tenant user still has no per-user identity to reference; add them to the
  destination first with `Add-OrchFolderUser` / `Copy-OrchFolderUser` (as you would copy a package
  before a process), then re-run the asset set/copy.

## [1.11.5] - 2026-07-07

### Fixed

#### Provider

- **Subfolders under a personal workspace are visible again** — `dir` / `cd` / `Get-Item` /
  wildcard resolution / `Remove-Item` now see the folders a solution deploy creates inside a
  personal workspace (`FolderType` `Solution`). Orchestrator changed this server-side: these
  subfolders used to arrive through `/odata/Folders` tagged `FeedType` `PersonalWorkspace` (their
  `-Recurse` ordering was fixed back in 0.9.12.2), but the endpoint no longer returns them at all —
  `$filter=ParentId eq <pwId>` comes back empty and `/odata/Folders(<subfolderId>)` 404s — so the
  whole subtree had become invisible. The folder catalog now also grafts these in from
  `/api/Folders/GetAllForCurrentUser`. Confidential-app connections skip the extra call (the
  endpoint returns an empty list for them anyway), and older Orchestrator versions that predate it
  degrade gracefully. Note: this restores *visibility*; deleting a `Solution` folder may still be
  refused server-side depending on the solution's lifecycle.
- **All personal-workspace subfolders are fetched, not just the first page** —
  `/api/Folders/GetAllForCurrentUser` (the source of the personal-workspace subtree) is a paged
  endpoint whose `take` is capped at 1000; the folder catalog issued a single un-paged request, so
  a tenant with more folders than one page would have silently dropped the tail (and any personal-
  workspace subfolders in it). It now pages on `skip` until the response's `Count` total is reached.
- **`-Recurse` lists a personal workspace's subfolders right after the workspace, not scattered
  among regular folders** — the grafted subfolders used to sort alphabetically by name in among
  every other folder's subtree instead of following their personal-workspace root. Both folder
  orderings now group personal-workspace subtrees with their root: `dir -Recurse` places them
  right after the root-level listing, and the folder walk behind the `-Recurse` entity cmdlets
  (`Get-OrchAsset -Recurse`, `Get-OrchCredentialAsset`, `Get-OrchProcess`, … — everything that
  uses `EnumFolders`) groups each workspace's subtree immediately after it, so e.g. a workspace
  subfolder's assets now list right after the workspace's own. Matches the non-recurse view and
  the Orchestrator web UI.

#### Platform Management

- **`Get-PmGroupLicense -ExpandAllocation` no longer truncates a group's members at 50** — the
  Automation Cloud license *allocations* endpoint began capping each page at 50 regardless of the
  requested page size, so a group with more than 50 licensed members silently returned only the
  first 50 (a group with 50 or fewer was unaffected, which is why the truncation looked
  intermittent). The cmdlet now keeps paging on `skip` until the server returns an empty page.
  Verified live on Automation Cloud — the endpoint honors `skip` and reports `totalCount`.
- **The Automation-Cloud-only licensing cmdlets now fail with a clear message on on-prem
  Orchestrator** — `Get-PmGroupLicense` / `Get-PmUserLicense` / `Get-PmLicense` /
  `Get-PmLicenseAllocation` / `Get-PmLicenseContract` / `Get-PmLicenseInventory` call license
  endpoints that exist only on Automation Cloud. On-prem Orchestrator answers the unknown route
  with its SPA `index.html` (HTTP 200), which the cmdlets used to deserialize as JSON and surface
  as a cryptic `'<' is an invalid start of a value`. They now report that the operation is
  available only on Automation Cloud.

## [1.11.4] - 2026-07-03

### Added

#### Cmdlets

- **`New-OrchUserMappingCsv` now also enumerates robot accounts** (Type `DirectoryRobot`), not just
  directory users — robot accounts own most per-user asset values in practice, and their names
  routinely differ between tenants, so leaving them out meant discovering the missing rows one drop
  warning at a time. Robot rows resolve against the destination *tenant user list* (the directory
  search may not return robot accounts; the tenant list is also what the copy matches per-user
  values against): same-named robots auto-fill, renamed ones are left empty to map by hand, and
  the row can simply be deleted when that robot's values are not needed. Robot rows carry "robot"
  in the SourceSource column. `Test-OrchUserMappingCsv` now checks tenant-user reachability first
  for every row — which both validates robot rows correctly and makes the check order match what
  the copy actually does.

### Fixed

#### Cmdlets

- **Folder-assignment checks and listings now read the union of `GetUsersForFolder`'s
  `includeInherited=true` and `false` forms** instead of trusting the `true` form to be a superset.
  In one customer Automation Cloud environment the `true` form omitted a directly-assigned robot
  account that the `false` form returned, so the asset copy dropped that robot's per-user values as
  "not assigned" (skipping per-user-only assets entirely), `Set-OrchAsset` / `Set-OrchCredentialAsset`
  / `Set-OrchSecretAsset -UserName` would have refused it, name completion (including
  `New/Update-OrchTrigger -MachineRobots`) missed it, and `Get-OrchFolderUser -IncludeInherited`
  paradoxically hid an assignment the no-switch form showed. The asymmetry is environment-dependent
  (it does not reproduce everywhere), but the union is correct by construction either way:
  `-IncludeInherited` now means "inherited in addition to direct" rather than "whatever the server's
  `true` form returns". Workaround on older versions: assign the account to a parent folder (the
  inherited entry is visible to the `true` form).

- **User mapping CSV lookups are no longer case-sensitive on `SourceUserName`** — every other
  UserName comparison in the pipeline ignores case, so a hand-typed row whose casing differed from
  the tenant's spelling silently failed to map.

- **The "not assigned" drop warning's `Copy-OrchFolderUser` example now uses the source user name**
  in `-UserName` — it previously showed the CSV-mapped destination name, which filters the source
  folder and would have matched nothing; when a mapping renamed the user the example now also
  points at passing the same `-UserMappingCsv`.

### Changed

#### Cmdlets

- **`Test-OrchUserMappingCsv` shows a per-entry progress bar** — rows whose source user needs the
  folder-by-folder fallback scan, or whose destination hits the directory search, can take a while
  on large CSVs.

- **`Test-OrchUserMappingCsv` aggregates its "not yet a tenant user" findings into one warning and a
  separate Pending count** instead of warning per row — on a fresh cross-org destination nearly every
  directory-user row is in that state until folder users are copied (assignment creates the tenant user
  automatically), so per-row warnings drowned the report in expected noise. When only Pending entries
  remain, the closing verdict now says to copy folder users before assets instead of flagging the CSV.

- **Cmdlets that need an endpoint the connected Orchestrator predates now say so.** `Get-OrchLibrary` /
  `Get-OrchLibraryVersion` with `-HostFeed` on Orchestrator below API v17 (the library-feeds endpoint is
  absent through 23.4 and present from 25.10, measured) and `Get-OrchProductVersion` below API v12
  (`/api/Status/Version` is absent on 20.10.16) used to surface a bare `Not Found`; both now report
  "Orchestrator API Version N does not support this operation." `Get-OrchPSDrive` is unchanged — it
  already tolerated the failure and leaves the ProductVersion column blank.

#### Diagnostics & robustness

- **Every Orchestrator-version gate now carries live measurements.** The remaining "does this work on
  v12 / v14 / v15?" TODO comments were replaced with evidence measured against 20.10.16, 21.10.4,
  22.4.4, 22.10.0, 23.4.0, and 25.10.2 (plus Automation Cloud), and the API-trigger copy gate was
  aligned with the cache floor it already deferred to. No behavior changes beyond the error messages
  above.

## [1.11.3] - 2026-07-02

### Added

#### Cmdlets

- **`Test-OrchUserMappingCsv` now also verifies each `DestinationUserName` is reachable as a destination
  *tenant* user**, not just resolvable in the destination directory. The copy cmdlets re-home per-user
  asset values against the destination tenant user list, so a mapping that only resolved at directory
  level validated clean and then dropped every per-user value at copy time. Such entries now warn up
  front, with a pointer at copying folder users (which auto-assigns directory users) before assets.

#### Provider

- **Asset copies now end with a one-line drop summary** — the total number of dropped per-user values
  and the distinct users / machines that failed to resolve — so the unresolved owners are listed even
  after the per-value warnings hit the throttle. The repeated "does not have user with Name" warning
  (destination tenant lacks the user entirely) is now throttled through the same budget as the
  "not assigned" one, and its users are included in the summary.

## [1.11.2] - 2026-07-02

### Fixed

#### Cmdlets

- **`Add-OrchUser` batch import no longer applies the last CSV row's `UpdatePolicyType`/`UpdatePolicyVersion`
  and `ES_*` execution settings to every user.** Rows with different values collapsed to the final row's
  settings (or to none, when the final row left them blank); they now post per row, like the other
  per-row fields.

- **`Set-OrchAsset` with a mix of existing and new names now creates the new assets.** Once any `-Name`
  matched an existing asset, every name took the update branch — `Set-OrchAsset Text Existing,BrandNew
  -Value x` updated `Existing` and silently never created `BrandNew`.

- **`New-OrchTrigger` / `Update-OrchTrigger` `-MachineRobots` now writes the robot relation the trigger
  screen displays.** The server persists that relation from the `ExecutorRobots` array the web dialog
  always sends alongside the pairs; without it the assignment saved but read back with an empty Account /
  `RobotUserName` null (observed on 22.10). The array is now derived from the pairs automatically unless
  `-ExecutorRobots` is given explicitly. Below API v12 the pairs are stripped (the DTO has no
  `MachineRobots` member there) and the derived `ExecutorRobots` carries the whole assignment;
  `-ExecutorRobots` alone on API v12+ now warns about the likely mix-up.

- **`Get-OrchFolderUser -ExportCsv`'s `Domain` column now round-trips into `Add-OrchFolderUser`.**
  `-Domain` did not bind from the pipeline, so re-imports silently posted the `autogen` default for
  every row; it now binds per row, like `Add-OrchUser -Domain`.

#### Provider

- **`Remove-Item` on an Orchestrator folder it cannot resolve now reports ObjectNotFound instead of
  silently succeeding**, and resolves the path literally like every other single-item operation — a
  leftover leaf-only wildcard unescape turned deleting a folder whose name contains a literal
  backtick-escaped wildcard into a silent no-op.

- **DU/TM drives no longer accept nested garbage paths** (`Test-Path Du1:\NoSuchThing\RealProject`
  returned true because only the last segment was matched) **and tolerate a null `PSDriveInfo`** by
  resolving the drive from the path. Their 2-arg `GetChildItems` (and the Orchestrator provider's) now
  delegates plain `-Recurse` as unlimited depth instead of 0 (unreachable via the current engine).

#### Diagnostics & robustness

- **Connection failures now carry the underlying socket/TLS error** in the message and inner exception —
  an untrusted certificate no longer surfaces as a bare "Could not connect … on any of N address(es)".

- **`Import-OrchConfig` reports a clear error for a config file without a `"PSDrives"` array** instead of
  a raw `NullReferenceException`; the DU/TM drive bootstrap likewise mounts nothing instead of failing.

- **`-UseInPrivate` sign-ins no longer accumulate throwaway Edge profiles in `%TEMP%`** — each launch
  sweeps the profiles earlier sign-ins left behind (recent or in-use ones are skipped).

- **Directory-object completion tooltips fall back to the identifier again** when the identity name is
  null (an operator-precedence slip made the fallback unreachable).

#### Authentication

- **On-prem user/password drives now populate `AccessToken` / `Claims` / `IsAuthenticated`.** The flow
  never stored the token in the auth manager, so `Get-OrchPSDrive` showed empty diagnostics for a
  successfully signed-in drive.

- **A failed on-prem user/password sign-in now reports the server's actual error**
  (`Authentication failed: <status> — <server message>`) instead of the generic empty-token message — or
  a raw JSON parse error on a proxy's HTML page. The response body is still never dumped.

## [1.11.1] - 2026-07-01

### Added

#### Cmdlets

- **`Add-OrchUser` gains a `-Domain` parameter**, mirroring `Add-OrchFolderUser -Domain`: on an
  EntraID-federated OnPrem organization where the web UI exposes a concrete domain (e.g. `frc` / `root`)
  instead of `autogen`, pass it here so the directory lookup and the posted user both use it. It stays
  opt-in — omit it and the historical `autogen` default applies (Automation Cloud / non-federated OnPrem).

- **`-Domain` now has argument completion** on `Add-OrchUser` and `Add-OrchFolderUser`. Candidates come
  from `/api/DirectoryService/GetDomains` with the default domain offered first. Non-federated tenants and
  Automation Cloud return no domains, so the completer is silently empty there and `autogen` continues to
  apply.

- **`Get-OrchUser`, `Get-OrchUserDetail` and `Get-OrchFolderUser` `-ExportCsv` now include a `Domain`
  column** (after `Type`). It round-trips back into `Add-OrchUser -Domain` / `Add-OrchFolderUser -Domain`
  on `Import-Csv | Add-Orch…`. The value is the user's directory domain where the server reports one (the
  partition domain on federated OnPrem) and is empty on non-federated tenants / Automation Cloud.

### Fixed

#### Cmdlets

- **`Get-OrchProcess` no longer fails with "OData query options are invalid" on API v20+
  Orchestrator.** The `/odata/Releases` list unconditionally requested `$expand=Environment`, but the
  `Environment` navigation (along with `EnvironmentName` / `EnvironmentId`) was removed from `ReleaseDto`
  in API v20 — so newer builds (confirmed on staging `26.3.0-s197`) rejected the query with a `400`
  ("Could not find a property named 'Environment' on type ...ReleaseDto"). The expand now includes
  `Environment` only below v20, where classic-folder deployments may still populate it; an unknown API
  version keeps it, preserving legacy behavior. Nothing consumed the nested `Environment` object, and
  `EnvironmentName` (used by `Compare-OrchProcess`) is a flat field returned independently of the expand.

- **`Get-OrchPSDrive` now fills `ProductVersion` for already-connected drives** without `-Force`. The
  column added in 1.11.0 only populated under `-Force` (or after `Get-OrchProductVersion`), so a drive
  that was already signed in still showed it blank. A plain `Get-OrchPSDrive` now fetches
  `/api/Status/Version` for drives that are already authenticated (one cheap call on the existing token);
  cold drives are still left untouched, so listing every drive never triggers an interactive sign-in.

- **A malformed `-MachineRobots` JSON value now fails with a clear, actionable error and skips the
  trigger** instead of being reported under a generic "deserialize" message and then still issuing the
  update. The error names the offending value and the expected shape
  (`'[{"UserName":"<account>","MachineName":"<machine>"}]'`); the trigger is left untouched. Applies to
  `New-OrchTrigger`, `Update-OrchTrigger`, `New-OrchApiTrigger` and `Update-OrchApiTrigger`.

## [1.11.0] - 2026-06-29

### Added

#### Cmdlets

- **`Get-OrchPSDrive` now shows a `ProductVersion` column** (between `Root` and `ApiVer`) with the
  Orchestrator product version reported by `/api/Status/Version`, also exposed as the `ProductVersion`
  property on the output object. It is a passive, cached read: a plain `Get-OrchPSDrive` that lists
  every drive never triggers a network call or an interactive sign-in, so the value appears only once it
  has been fetched — by `Get-OrchProductVersion` or by `Get-OrchPSDrive -Force` (which now warms the
  cache). Drives whose version has not been fetched show an empty value.

### Changed

#### Cmdlets

- **BREAKING — `Import-OrchConfig` now always re-reads the configuration file and re-mounts the drives,
  and the `-Force` switch has been removed.** Previously the cmdlet silently did nothing when the file
  was unchanged since the last mount, which was confusing — running `Import-OrchConfig` and seeing
  nothing happen — and the work saved is negligible. Re-mounting clears each drive's cached sign-in, so
  the next use of a drive re-authenticates; that is intentional, and is how you pick up a fresh
  directory sign-in after signing in to the organization URL in the browser. Scripts that passed
  `Import-OrchConfig -Force` should drop the switch.

- **The local-user advisory shown for an Entra-ID-integrated organization was reworded** to match the
  Orchestrator web banner: it now names the organization-specific sign-in URL and the
  sign-out → org-URL → `Import-OrchConfig` recovery steps.

### Fixed

#### Cmdlets

- **The Entra-ID local-user advisory is now actually displayed.** It was detected correctly, but a gate
  latched shut before the advisory could be shown: a probe taken before the token / partition id / auth
  setting were available, or an unrelated advisory (e.g. the `IgnoreSslErrors` notice) draining first,
  would permanently suppress it for the rest of the session. The gate now latches only on a conclusive
  outcome and is re-armed on `Switch-OrchCurrentUser`.

## [1.10.0] - 2026-06-24

### Added

#### Cmdlets

- **`Copy-OrchBucketItem` — copy the files inside storage buckets directly from one folder, drive, or
  tenant to another.** The bucket-file counterpart of `Copy-OrchQueueItem`: a folder copy
  (`Copy-Item -Recurse`) and `Copy-OrchBucket` reproduce only the bucket *definition*, while this
  carries the *contents*. Each file is streamed from the source's pre-signed read URI straight into the
  destination's pre-signed write URI with **no local staging** — the read runs through the source
  drive's connection and the write through the destination's, so each side's proxy/SSL applies. (The
  `Export-OrchBucketItem` → disk → `Import-OrchBucketItem` round-trip remains the right tool when you
  need the files on local disk for backup, inspection, or editing.) `-Name`, `-FullPath` and
  `-Destination` are mandatory and positional (matching the `Export-OrchBucketItem` argument order);
  there is no silent "copy everything" default, so pass `*` to mean all buckets or all files.
  `-DestinationBucket` retargets a single source bucket to a differently-named destination bucket and
  tab-completes against the destination folder's buckets. Copying a bucket onto itself is a no-op (it
  warns), while a same-folder copy to a *different* bucket is allowed; a copy is also skipped per file
  when the source and destination resolve to the same physical storage object (e.g. two Orchestrator
  buckets — even in different tenants — backed by the same external S3/Azure bucket), so a file is
  never streamed onto itself. The source content-type is preserved. The successfully-copied source files are emitted, so
  `Copy-OrchBucketItem … | Remove-OrchBucketItem` performs a transaction-safe copy-then-delete move.

- **The bucket-item cmdlets compose via the pipeline.** `Get-OrchBucketItem`, `Export-OrchBucketItem`,
  `Copy-OrchBucketItem`, and `Remove-OrchBucketItem` now alias `-Name` as `-Bucket`, so a piped
  bucket-file object binds the bucket/folder/file by property name. This makes `Get-OrchBucketItem` a
  filterable file-selector front end: select with the full power of `Where-Object` (by size,
  content-type, date, … — beyond what a `-FullPath` wildcard can express) and pipe the exact set into
  `Export-` (download), `Copy-` (copy), or `Remove-OrchBucketItem` (delete). For example,
  `Get-OrchBucketItem docs * | Where-Object ContentType -eq 'application/pdf' | Export-OrchBucketItem -Destination C:\pdfs`.

### Changed

#### Cmdlets

- **BREAKING: `Remove-OrchBucketItem` now requires `-Name` and `-FullPath`.** Both were previously
  optional, so a bare `Remove-OrchBucketItem -Recurse` — or `Remove-OrchBucketItem MyBucket` without
  `-FullPath` — would delete files by omission, in the worst case every file in every bucket. They are
  now mandatory, aligning the cmdlet with the rest of the `Remove-Orch*` family (which all require a
  mandatory `-Name`) and closing that footgun. To delete all files in a bucket, pass `*` explicitly:
  `Remove-OrchBucketItem MyBucket *`.

### Fixed

#### Cmdlets

- **`Import-OrchBucketItem` now sets a correct content-type for many more file extensions.** A range of
  common formats were missing from the extension → MIME-type table, so they were uploaded as
  `application/octet-stream`. Added mappings for text/config/code (`.md`, `.markdown`, `.yaml`/`.yml`,
  `.log`, `.tsv`, `.ini`, `.conf`, `.properties`, `.toml`, `.sql`, `.mjs`, `.xaml`), modern images
  (`.avif`, `.heic`/`.heif`, `.jfif`), audio/video (`.m4a`, `.aac`, `.ogg`, `.opus`, `.wma`, `.webm`,
  `.mkv`, `.m4v`, `.mpeg`/`.mpg`, `.3gp`), archives (`.tgz`, `.bz2`, `.xz`), OpenDocument/EPUB
  (`.odt`, `.ods`, `.odp`, `.epub`), and fonts (`.woff`, `.woff2`, `.ttf`, `.otf`, `.eot`). `.js` was also
  updated from the deprecated `application/javascript` to `text/javascript` (RFC 9239), matching `.mjs`.
  Files whose extension is still unknown remain `application/octet-stream`, and `Copy-OrchBucketItem`
  continues to preserve the source's content-type.

- **A transient server error no longer wedges the cache for the rest of the session.** HTTP **500**
  and **502** responses were treated as deterministic and cached per slot, so after a single transient
  blip every later call for that entity — including tab-completion — re-threw the cached error without
  retrying, until `Clear-OrchCache` / `Import-OrchConfig`. They are now cached only briefly (a
  **2-minute TTL**) and then expire, so the slot self-heals once the server recovers: tab-completion
  stays fast during the outage but recovers on its own afterward. Genuinely deterministic statuses
  (400/403/404/410/501) still cache until explicitly cleared, and statuses the retry layer already
  treats as transient (429/503/504) are still never cached — keeping the cache and retry layers
  consistent about what "transient" means.

## [1.9.7] - 2026-06-21

### Added

#### Cmdlets

- **Progress bars across the module**, now naming the item currently being processed. The name was
  previously left off because showing wide characters (Japanese/Chinese/Korean/emoji) in a progress
  bar breaks its rendering (**PowerShell issue #21293**); this release works around that by replacing
  each run of wide characters with `[N]` (N = hidden character count), keeping the narrow/ASCII parts
  of a name visible (e.g. `Invoice請求Folder` → `Invoice[2]Folder`), so the bars can finally be
  informative. Read cmdlets that fan out over folders/drives (e.g. `Get-OrchAsset`, `Get-OrchQueue`,
  `Get-OrchProcess`, the `Get-Orch*Version` / `*Item` pairs, the Du/Df/Tm getters) show a **real
  percentage** as their parallel fetches complete; mutation cmdlets (`Set`/`Remove`/`Add`/`Update`/
  `New` across assets, queues, triggers, users, folder users/machines, licenses, …) show per-item
  progress as they write. A version gate restores full names once the upstream fix (PR #26185) ships.

### Changed

#### Cmdlets

- **`Get-OrchProcess` (list-only path) fetches each folder's processes in parallel** (cap=4) via
  `OrchThreadPool.RunForEach`, instead of one folder at a time, matching the other folder-scoped Get
  cmdlets.
- **The two-phase Get cmdlets now show a real percentage.** `Get-OrchPackageVersion`,
  `Get-OrchLibraryVersion`, `Get-OrchTestDataQueueItem`, `Get-OrchUserDetail`,
  `Get-Orch{Asset,Bucket,Queue}Link`, `Get-PmGroupLicense`, and `Get-PmGroupMember` run their two
  phases **sequentially** (list parents, then fetch children) so each phase's bar has a known
  denominator. `Get-OrchUserDetail`'s bar in particular changes from a running index with no total to
  a real percentage. Trade-off: output no longer streams during the listing phase — negligible for
  the common single/few-folder case, a slightly later first object under a large `-Recurse`.

### Internal

- Added `ProgressExtensions.WithProgressBar<T>()` — an enumerable wrapper mirroring `WithCancellation`
  — for single-threaded loops, and `OrchThreadPoolImpl.GetResultWithProgress()` for parallel
  `RunForEach` loops (fills the bar with the true completed-count, names the item being awaited).
- Removed `ChainedThreadPool` / `OrchThreadPool.RunForEachChained` (~200 lines of streaming
  producer/queue/dual-phase-semaphore code): every two-phase cmdlet now uses two sequential
  `RunForEach` passes, leaving a single parallel primitive.

## [1.9.6] - 2026-06-20

### Added

#### Cmdlets

- **`Get-OrchQueueItem -Id`** — fetch specific queue items by id. Accepts multiple comma-separated
  values, emitted as a single OData `Id in (...)` filter (one server round trip, with the same
  `$expand`'d shape and Path / PathName / Name enrichment as every other filter). Tab completion on
  `-Id` suggests ids already loaded in the cache for the targeted queue(s) and excludes ids already
  typed on the same `-Id` list. Live-verified on Automation Cloud v20.

### Changed

#### Provider

- **`Copy-OrchAsset` per-user-value drop warnings are now actionable, and `-WhatIf` previews them.**
  When a per-user asset value's user or machine isn't assigned to the destination folder, that value
  is dropped (the server would otherwise silently discard it, and could wipe the asset's global value).
  The warning now states the value `is dropped` and shows a copy-paste-ready remediation —
  `Copy-OrchFolderUser -Path <src> -UserName <user> -Destination <dst>` (or `Copy-OrchFolderMachine`
  for machines), with paths / names single-quote escaped. `-WhatIf` emits the same warnings without
  copying, so the loss is visible before committing. To avoid flooding when many values drop, after
  the 5th drop in one copy a single bulk hint
  (`Copy-OrchFolderUser -Path <src> * -Destination <dst>`) is emitted and the rest are suppressed.
  Scoped to direct `Copy-OrchAsset`; `Copy-Item -Recurse` also copies folder users / machines, so
  nothing is dropped there. Live-verified on Automation Cloud v20.

### Fixed

#### Cmdlets

- **`Update-OrchQueue` (and any queue edit) failed on Orchestrator v11–v13.** When a field absent
  from the older `QueueDefinitionDto` (`Tags`, `Encrypted`, `IsProcessInCurrentFolder`,
  `FoldersCount`) reached the request, the server rejected the whole call with
  `"queueDefinitionDto must not be null"` (HTTP 400). These `< v14` fields are now stripped for the
  `Edit` / `Put` paths as well as `Create` (in the shared `StripQueueFieldsForApiVersion`), so queue
  edits survive on v11–v13. Live-reproduced and fixed on 21.10.4 (API v13). (Long-standing — the
  strip previously covered only the create path.)
- **`Get-OrchBucketLink` could return stale folder-sharing after a folder move / cache clear.**
  `ClearFolderCache` dropped the folder's `AssetLinks` and `QueueLinks` entries but not
  `BucketLinks` — all three are the same id-keyed tenant cache and none are auto-cleared per folder,
  so a stale `BucketLinks` entry survived e.g. `Move-Item`. `ClearFolderCache` now drops
  `BucketLinks` for the folder too, symmetric with assets and queues. (Long-standing.)

### Internal

- Consolidated queue retention defaulting into `OrchAPISession.CreateQueue` (kept the Cloud `None`→`Delete` guard).
- Queue-item by-id now goes through the `QueueItems` cache as an `Id in (...)` filter; removed the `GetQueueItemById` endpoint.
- Removed a duplicate `SearchPmDirectoryCache` clear in `ClearTenantCache`; folded the trigger executor-robot fetch into `TriggersDetailed` (removed the `GetTrigger` shim).
- Moved the provider's `Invoke-Item` handler to `InvokeItem.cs`; simplified `ConsoleCancelHandler`.
- `CopyAssets` refactor: the real copy and `-WhatIf` preview share one drop path, throttled by `DropWarningBudget`.

## [1.9.5] - 2026-06-19

### Fixed

#### Provider

- **`dir` / `dir -Recurse` showed a top-level folder's parent as `Orch1:` instead of `Orch1:\`** in
  the `Directory:` group header (and `Split-Path -Parent` of a root child returned the bare
  `Orch1:`). `GetChildName` already re-rooted a bare drive to `Orch1:\`, but the symmetric
  `GetParentPath` did not, so a top-level item's parent lost its trailing separator. `GetParentPath`
  now re-roots the bare drive too, matching the FileSystem provider. Display-only. (Introduced in
  1.9.4, when the `Directory:` grouping moved to the engine-supplied `PSParentPath` — which derives
  from `GetParentPath`; the underlying re-rooting gap was older but only surfaced in the header then.)
- **`Get-Item` and `dir` could not round-trip a folder whose name contains a PowerShell wildcard
  metacharacter (`*` or `?`) through `-LiteralPath`.** They emitted the item's `PSPath`
  wildcard-escaped (e.g. ``Orch1:\Fin`*ce``). Taken literally by a built-in `-LiteralPath`, that
  pre-escaped path carries a stray backtick and no longer matches the folder; and the module's own
  `-LiteralPath` resolver, which re-escapes once before resolving, double-escapes it. So both
  `Get-Item Orch1:\Fin*ce | Get-Item -LiteralPath $_.PSPath` and `dir | <cmdlet> -LiteralPath` broke
  for such names. `Get-Item` / `dir` now emit the `PSPath` RAW (drive-qualified, not wildcard-escaped),
  matching `Get-ChildItem -Name` — and the FileSystem provider, which likewise emits a raw
  `PSPath` / `PSChildName` for wildcard-character names and round-trips through `-LiteralPath`
  (verified on Windows with an `a[1]` folder). Only names containing `*` or `?` were affected (the
  escape was a no-op for every other name). (Introduced in 1.8.0, when `-LiteralPath` / `PSPath`
  binding was added; the already-present emit-side escaping then broke the rebind.)
- **`NormalizeRelativePath` could resolve a nested path to the wrong folder when its leaf shared a
  top-level folder's name.** The folder-casing canonicalization looked up the *relative* result as if
  it were a full path, so relativizing e.g. `Orch1:\Development\Sub` against `Orch1:\Development`
  returned `sub` when an unrelated top-level `sub` folder existed. It now canonicalizes casing from
  the *full* path's actual folder (like the FileSystem provider), so each segment keeps its catalog
  casing and a same-named top-level folder no longer wins. (Long-standing.)

#### Cmdlets

- **`Copy-OrchRole` corrupted the source drive's cached roles.** It iterated the source drive's
  cached `Role` objects and passed each straight to the create call, which strips fields on the
  object in place — so a later `Get-OrchRole` on the *source* drive returned null Ids / permissions
  until the cache was cleared. The role is now deep-copied before the create call (matching every
  other Copy/Update cmdlet), isolating the cached object's nested permission graph. (Long-standing —
  `Copy-OrchRole` has lacked the peer cmdlets' deep-copy since early in its history.)

### Internal

- Centralized the scattered `ApiVersion >= N` / `< N` magic-number gates in the queue / release /
  alert / package paths behind named predicates, and extracted the per-version field-strip and
  paged-request URL composition into testable static helpers — behavior-preserving, with new unit
  coverage (API floor predicates, queue/release field stripping, paged-URL composition).
- Hardened and unit-tested the provider's path / navigation layer. The child-enumeration globber
  (`HasChildItems` subfolder detection, `dir` / `dir -Recurse` depth-filtering and parent-grouped
  ordering, `-Name` / wildcard selection) and the `New-Item` leaf extraction were pulled out of the
  `OrchProvider` overrides into pure, drive-free helpers with regression coverage — closing a gap
  where this historically fragile globber logic could only be verified against a live tenant. This
  also fixed two within-cycle regressions from the drive-root `GetParentPath` re-rooting above (both
  introduced and fixed since 1.9.4; never shipped): a top-level `New-Item` dropped the first
  character of the folder name, and `cd <tab>` at a drive root completed to `.\Orch1:\Autopilot`
  instead of `.\Autopilot` (the re-rooted parent broke the base provider's parent-walk
  relativization at the drive root; `NormalizeRelativePath` now relativizes the drive-root base by
  string prefix like the FileSystem provider). Added direct tests for the `PathTools` path
  primitives, and an in-process runspace harness that drives the real PowerShell engine globber
  against a seeded drive (wildcard resolution through `HasChildItems`, `Split-Path` / `PSParentPath`
  drive-root re-rooting, `dir` enumeration, `-LiteralPath` literal wildcard names, case-insensitive
  resolution, and the drive-root relativization above). Test-only; the shipping module
  gains a few `internal` test seams but no behavior change, and only the test project references the
  PowerShell SDK.

## [1.9.4] - 2026-06-18

### Fixed

#### Provider

- **`dir` / `dir -Recurse` lost its `Directory:` section headers** and rendered every folder as
  one flat list — which read as "only the root-level folders are listed". The Folder table view
  grouped on a `Path` property that had since been removed from the Folder entity, so the grouping
  key was always empty. It now groups on the engine-supplied `PSParentPath` note-property (the same
  mechanism the built-in FileSystem provider uses), so the `Directory:` headers are back. The other
  entity views are unchanged. Display-only — no change to the objects emitted.

#### Cmdlets

- Two mismatched `FullyQualifiedErrorId`s are corrected: deserializing a trigger's executor robots
  reported `GetRobotsFromFolderError` and deserializing its machine-robot sessions reported
  `GetUsersError`; both now carry a descriptive id matching the operation.

#### Cross-platform

- **`-TimeZoneId` tab-completion now suggests Orchestrator-valid ids on Linux/macOS.** The
  completer listed the host OS's time-zone ids, which are IANA ids (e.g. `Asia/Tokyo`) on
  Linux/macOS — but Orchestrator's `-TimeZoneId` requires a **Windows** time-zone id (e.g.
  `Tokyo Standard Time`) and rejects IANA ids with *"not a valid windows time zone id"*. The
  completer now emits Windows ids on every platform (from the live OS list on Windows, and an
  embedded Windows time-zone table on Linux/macOS), so completions are accepted by Orchestrator
  everywhere. (`-TimeZone`, which takes the display name and is resolved server-side, is
  unaffected.)

### Security

- The per-drive config file — which holds plaintext credentials (AppSecret / PAT / password) — is
  now created with owner-only permissions on Linux/macOS (`0600`) instead of inheriting the umask.
  On Windows it continues to rely on the restrictive per-user profile ACL.

### Internal / CI

- The three folder-scoped trigger enable/disable cmdlets (`Enable`/`Disable-OrchTrigger`,
  `-OrchApiTrigger`, `-OrchEventTrigger`) were consolidated onto a shared
  `EnableFolderEntityCmdletBase`, mirroring the existing `RemoveFolderEntityCmdletBase`.
  Behavior-preserving, with one intentional alignment: a failed per-folder fetch is now reported
  against the folder uniformly (`ApiTrigger`/`EventTrigger` previously reported the drive).
- The drive's folder catalog moved behind a dedicated tenant-scoped `FolderCache`, replacing two
  hand-maintained list fields. It self-registers for `Clear-OrchCache` / `ClearTenantCache`,
  publishes both folder sort-projections in a single atomic write, and supports targeted removal so
  deleting a folder drops just that subtree instead of clearing and refetching the whole catalog.
  Behavior-preserving.
- The Linux/macOS CI test matrix added in 1.9.3 now passes: two test classes had hard-coded
  Windows path separators (corrected to be platform-aware; the underlying path conversion was
  already cross-platform), and the `-TimeZoneId` completer gap above was surfaced and fixed.
- Added regression tests with no behavior change: the 1.9.3 security fixes (the `Invoke-OrchApi`
  same-origin token guard and the `Get-OrchLog -JobKey` GUID validation), entity-layer purity,
  exported-command ↔ help-page parity, drive cache-field wiring, the PKCE authorize-URL builder,
  and the folder-enumeration ordering. Several large methods were split into pure, testable
  helpers and a duplicated JWT base64url decoder was consolidated — all behavior-preserving.

## [1.9.3] - 2026-06-17

### Security

- **`Invoke-OrchApi` only sends the drive's token to the drive's own origin.** An absolute
  `-ApiPath` URL is now accepted only when its scheme + host + port match the drive's Orchestrator,
  Identity, or Portal base URL. Previously any absolute URL was used verbatim, so the drive's live
  bearer token would be sent to an arbitrary (and possibly `http`-downgraded) host. Pass a relative
  API path, or use `-Identity` / `-Portal`, to reach the drive's own deployment.
- **`Get-OrchLog -JobKey` is validated as a GUID** before it is placed in the OData `$filter`, so a
  crafted value cannot alter the filter expression (you also get a clear client-side error instead of
  an opaque server `400`).

### Fixed

#### Cross-platform

- **Interactive PKCE sign-in with `-UseInPrivate` no longer fails on Linux/macOS.** The Edge
  InPrivate launch is Windows-only; on other platforms (and when Edge is not installed) it now falls
  back to the default browser, so the sign-in completes everywhere.
- **CSV export defaults to UTF-8 (with BOM)** instead of the OS ANSI code page. On Windows-ja this
  fixes Shift-JIS corruption of non-ASCII names on re-import, matches what PowerShell 7's `Import-Csv`
  reads by default, and makes export/import round-trips identical across Windows, Linux, and macOS.

### Docs / CI

- README documentation index resynced with the docs site (adds the Folder Operations and AI
  Integration guides); migration-guide feedback now routes to GitHub Discussions/Issues.
- CI now builds and runs the unit tests on Linux and macOS in addition to Windows.

## [1.9.2] - 2026-06-14

### Added

- **The authorize URL handed to the browser is written to the log file** when the drive's
  `Logging.Enabled` is on, under an `=== Authorize URL handed to the browser ===` heading. This is the
  PKCE sign-in request exactly as UiPath Identity receives it, so a failing interactive sign-in can be
  diagnosed from the request side — complementing `Resolve-OrchAuthError`, which works from the error
  response. The URL contains no secrets (only `client_id`, `redirect_uri`, `scope`, and the public PKCE
  code challenge), and it is gated by `Logging.Enabled` alone, independent of the log level.

### Fixed

#### Pipe-to-update data loss (an entity piped into New-/Update-Orch*)

- **`Get-Orch* | New-/Update-Orch*` no longer corrupts or wipes a field when the whole entity is piped
  in.** A producer's rich property (`Tag[]`, `WebhookEvent[]`, `RobotUser[]`, `RobotExecutor[]`) bound
  to a string-array parameter by coercing each object through its default `ToString()` to a type-name
  string, so the cmdlet matched nothing and overwrote/wiped the field on save:
  - `-Tags` (New-/Update-OrchProcess, -Queue, -Bucket, -Machine, -BusinessRule): tags were replaced
    with garbage.
  - Webhook `-Events`: `Get-OrchWebhook | Update-OrchWebhook` wiped the event subscriptions.
  - Machine `-RobotUsers` and Trigger `-ExecutorRobots`: the robot assignment was wiped.
  These now bind via argument transformations to the value the cmdlet matches on (tag `Name=Value`,
  event type, robot Id / name), so piping an entity preserves its assignments. The matching also
  accepts the robot Id so a piped RobotUser round-trips even for modern robots (whose UserName is null).

#### CSV import / round-trip

- Multi-value robot columns round-trip through `Import-Csv | Update-OrchMachine` (`-RobotUsers`) and
  `Update-OrchTrigger` (`-ExecutorRobots`): the comma-joined cell is now split (matching the New-
  cmdlets) instead of being treated as one wildcard that matched no robot.
- Backtick-escaped commas are honored in `-Tags`, `Update-OrchUser -Roles`, and
  `Remove-OrchPmGroupMember -GroupName`, so a value that legitimately contains a comma is no longer
  mis-split.
- `Add-OrchUser` applies `IsExternalLicensed` per row in a CSV/pipeline batch.
- **A single-column CSV (no commas) is imported correctly.** The shared multi-line CSV parser only
  finalized a record when a row contained at least one comma, so a comma-less file was misread as a
  single unterminated multi-line field and its rows were dropped. End-of-line with balanced quotes now
  ends a record regardless of column count, fixing `Import-OrchQueueItem` / `Import-OrchTestDataQueueItem`
  on single-column files.
- **`Import-Csv | New-Item` preserves a folder's `FeedType` and `Description`.** The provider's dynamic
  parameters were not bound from the pipeline by property name, so a folder CSV round-trip silently
  dropped them — every recreated folder came back as a modern (Processes) folder with no description.
  `New-Item` now reads them off the piped row, the same way it already reads `-Name`.

#### Locale / culture

- OData `$filter` timestamps and JSON date bodies are written culture-invariantly (ISO-8601), so a
  non-US locale (e.g. one using `.` as the time separator) no longer produces a malformed `$filter`
  or JSON body.
- `Get-OrchCalendarDate -ExportCsv` writes excluded dates as invariant ISO-8601 so the CSV round-trips
  across locales.
- `Add-OrchCalendarDate` no longer issues a duplicate-creating PUT when re-adding an already-excluded
  date at a non-UTC offset (a `DateTime` Kind mismatch had defeated the de-duplication).

#### Entity copy fidelity

- `Copy-OrchQueue` preserves `RetryAbandonedItems` and copies the correct stale-retention action;
  `Copy-OrchProcess` keeps the package `AutoUpdate` policy.

#### Provider / cmdlets

- `Get-Item -LiteralPath` resolves a backtick-named folder literally instead of unescaping it.
- `New-Item` stops after an invalid `-FeedType` instead of creating the folder anyway.
- `Ctrl+C` stops the list cmdlets (`Get-OrchProcess` and the rest) cleanly with a single stop instead
  of flooding errors.
- `Get-OrchPmGroup` tolerates a member with an unknown or absent `objectType` (one odd member no longer
  aborts the whole group read).
- Large package / library / execution-media downloads are interruptible with `Ctrl+C`.
- `Update-OrchUser` / `Copy-OrchUser` match `-UserName` by UserName **or** EmailAddress (Azure AD B2B
  guests whose tenant UserName differs from their email).
- `Add-OrchRoleToFolderUser` / `Remove-OrchRoleFromFolderUser` match and tab-complete `-Roles`
  consistently on the role name, so a completed value always resolves and Add/Remove are symmetric.
- Tab completion no longer breaks after a colon-form switch (`-Switch:$true`). The completer
  mis-classified the colon form as a value-taking parameter and swallowed the following positional
  argument as its value, so completion for the next parameter failed. Switch parameters are now detected
  by name (whether bare or colon form), and a `-Param:value` element is treated as self-contained.
- The directory-search query is URL-escaped; the package/library upload response no longer throws on an
  empty result array.
- `dir -ExportCsv` on a folder no longer throws a `NullReferenceException` when nothing matches (it
  writes a header-only CSV instead), and duplicate-name suppression is applied on both the CSV and
  non-CSV export paths so exported rows stay consistent and don't collide on `Import-Csv | New-Item`.
- `Get-OrchJob` / `Get-OrchQueueItem` return the correct items for `-First` / `-Skip` when a `-RobotId` /
  `-ReviewerUserId` filter forces batched requests: the per-batch (independently server-sorted) results
  are now re-sorted globally before `-Skip` / `-First` are applied. `Get-OrchJob` also clamps a very
  large `-First` so it cannot overflow to a negative take (which silently dropped all output), and
  `Get-OrchQueueItem` treats a negative `-Skip` as `0`.
- `Open-OrchLogLocation` works on macOS — it opens the log folder via `open` instead of warning that the
  platform is unsupported. On Windows and macOS, when invoked from an Orch drive it now reveals that
  drive's log subfolder selected inside its parent (Explorer `/select`, Finder `open -R`).

#### HTTP

- A non-idempotent `POST` (e.g. add queue item, create) is no longer retried on `503` / `504` (which
  could duplicate a write that already committed); `429` still retries for all methods.

#### Connectivity (NAT64 / IPv6-only networks)

- **A request no longer hangs indefinitely on IPv6-only / NAT64+DNS64 networks.** On such a network a
  synthesized backend address can complete the TCP handshake but black-hole the TLS handshake (broken
  Path-MTU discovery drops the large Certificate flight). The default in-order dialer connected to that
  address and then wedged in the synchronous TLS handshake — where `HttpClient`'s timeout does not fire —
  so a call could hang forever (e.g. `Copy-Item` stalled while copying test data queue items). All HTTP
  clients now dial through a Happy Eyeballs connector (RFC 8305 §4/§5 address ordering and staggered
  attempts, plus the Happy Eyeballs v3 rule of treating *TLS-handshake completion* — not the TCP connect
  — as success): every resolved address is tried with staggered TCP+TLS attempts interleaved by family
  (IPv6 first), and the first whose TLS handshake completes wins, routing around the dead paths. Because
  this runs on the async path, `HttpClient`'s timeout and `Ctrl+C` now abort a stuck connect instead of
  hanging. Connections through an explicit proxy keep the platform's native dialer.

#### Cache freshness

- `Update-OrchProcessVersion` / `Reset-OrchProcessVersion` invalidate the detailed-release cache, so a
  following `Get-OrchProcessDetail` shows the new version.
- `Stop-OrchTestSetExecution` drops just the cancelled execution's stale cache entry.

#### Display

- `Get-OrchAssetLink` / `-BucketLink` / `-QueueLink` use a single `EntityLink` view (the per-noun view
  names never matched the emitted type, so the table was a raw property dump). `Get-OrchApiTrigger` /
  `Get-OrchEventTrigger` now populate the `Release` column. `Get-OrchTaskCatalog` shows the
  `FoldersCount` column (was a typo).
- `Get-OrchMachine` surfaces machine slot fields that had drifted out of the entity model
  (`HostingSlots`, `AppTestSlots`, `PerformanceTestSlots`, `ServerlessLicensingModel`, and the
  live-only `AgentSlots`).

#### Authentication / sign-in

- **Interactive (PKCE) sign-in works on macOS.** The `scope` parameter of the authorize URL was not
  URL-encoded, and scopes are space-delimited. Windows browsers silently repair raw spaces in a URL,
  masking the bug; on macOS the launch path splits the URL at the first raw space, dropping everything
  after the scope value — including `redirect_uri` — so Identity rejected the sign-in with
  "Invalid redirect_uri" even though the app registration and config were correct.

#### Asset / calendar creation

- **`Set-OrchAsset` and `Add-OrchCalendarDate` warn instead of silently skipping** when a `-Name`
  containing wildcard characters matches no existing entity and would otherwise create a new one
  (a name with wildcard metacharacters cannot be created literally). The warning shows the
  backtick-escaped `-Name` to use for the literal name.

### Changed

- **`Scope` on a personal-access-token drive is now treated as a client-side declaration only.**
  A PAT's scopes are fixed server-side when the token is created, so the config `Scope` cannot change
  what the token is authorized to do. PAT drives no longer emit the misleading "Ensure the ... scope is
  included" / "Scope is not specified!" warnings, and the API-version detection is always attempted for
  PAT drives instead of being gated on `Scope` containing `OR.Settings` (falling back gracefully when
  the token lacks the scope). Declaring `Scope` on a PAT drive remains meaningful only as the opt-in
  that mounts the `Du*`/`Tm*` companion drives.
- The config templates' PAT sample (all 7 locales) no longer contains a `Scope` line; a comment now
  lists the minimum scopes to select when creating the token on the Preferences page and explains the
  remaining `Du*`/`Tm*` opt-in role of `Scope`.
- **`Invoke-OrchApi` takes the API path as its first positional argument.** `Invoke-OrchApi odata/...`
  previously bound the string to `-Path` and then prompted for the mandatory `-ApiPath`. `-ApiPath` is
  now Position 0 (it already aliases `-Uri`, matching `Invoke-RestMethod`), and `-Path` / `-LiteralPath`
  bind by name or pipeline only.

### Deprecated

- `Get-OrchAsset -ExportCredentialCsv` is deprecated in favor of `Get-OrchCredentialAsset -ExportCsv`
  (help updated; the on-disk CSV format is unchanged, so existing files keep importing into
  `Set-OrchCredentialAsset`). Each asset type's CSV export now pairs with its own cmdlet family:
  `Get-OrchCredentialAsset -ExportCsv` ↔ `Set-OrchCredentialAsset`, `Get-OrchSecretAsset -ExportCsv` ↔
  `Set-OrchSecretAsset`.

### Performance

- `Enable-OrchTestSetSchedule` / `Disable-OrchTestSetSchedule` skip schedules already in the target
  state and issue one batched `SetEnabled` call per folder instead of one request per schedule.

### Tests

- Added auth-flow-selection unit tests and a regression suite (C# unit + live Pester) that reproduces
  the post-1.9.1 fixes (failing on the v1.9.1 build, passing on this release).
- The live Pester suite is drive-configurable: every test honors `$env:UIPATHORCH_TEST_DRIVE` (and
  `$env:UIPATHORCH_TEST_REF_DRIVE` for the read-only reference drive), defaulting to the prior literals,
  so the suite can target any mounted drive.
- Added `Tests/Invoke-AllTests.ps1`, a runner that gives each live Pester file a clean fixture
  (reset + import) and pins the current location to the disposable tenant, so the whole suite runs
  reliably instead of cascading into mass failure when run together; documented in `Tests/README.md`.
  Two files were made self-sufficient to match: `CopyTestDataQueueMigration` creates its own scratch
  folders, and `UpdateOrchTriggerMachineRobots` skips cleanly (instead of failing) when its
  environment-specific trigger/machine fixture is absent.

## [1.9.1] - 2026-06-09

### Added

- `Get-OrchUserSession -OrderDescending` to reverse the sort direction (ascending stays the default).

### Fixed

- **On-premises username/password and PAT drives: token renewal no longer breaks after expiry.**
  These modes have no refresh token, but renewal always sent a `refresh_token` grant with an empty
  token, which failed once the token passed its expiry fallback and left the drive unusable until
  re-import. Renewal now re-runs the initial request instead — username/password re-authenticates via
  `/api/Account/Authenticate`, PAT re-applies the stored token, confidential apps re-request via
  `client_credentials`. The interactive (PKCE) refresh-token flow is unchanged.
- `Get-OrchUserSession`: invalid `-State` / `-Type` / `-OrderBy` values now raise a clear error
  instead of a `KeyNotFound` crash; unknown API status codes pass through unchanged.
- `Get-OrchQueueItem`: the no-filter cache-output path no longer drops every item under the default
  `-OrderBy Id` (it previously emitted nothing when re-displaying already-cached items).
- `Move-Item` on a folder now rejects cross-drive and self/descendant moves with a clear error,
  instead of a confusing "not found" or a silent move into a same-named folder on the wrong drive.
- Concurrency hardening: token and expiry fields are published with memory barriers (`volatile`);
  the async log writer uses a dedicated lock instead of `lock(this)`; the rate-limiter token refill
  is serialized so overlapping timer callbacks cannot exceed the cap.

### Changed

- Internal: shared OData time-range filter helper for `Get-OrchJob` / `Get-OrchQueueItem`;
  cache-output sort extracted into pure, unit-tested functions; new unit tests (cross-tenant
  folder-name rebasing, Move-Item guards, OData time filters); CI pins PlatyPS to 1.0.1.

## [1.9.0] - 2026-06-08

### Added

- **`Compare-Orch*` — a read-only family that diffs entities between two folders or tenants for
  migration verification.** Entities are matched by Name (not the tenant-local Id), and only
  migration-relevant properties are compared (volatile Id / Key / timestamps are ignored). The
  cmdlets:
  - **Folder-scoped** (support `-Recurse`): `Compare-OrchAsset`, `Compare-OrchProcess`,
    `Compare-OrchQueue`, `Compare-OrchTrigger`, `Compare-OrchApiTrigger`, `Compare-OrchEventTrigger`,
    `Compare-OrchBucket`, `Compare-OrchFolderUser`, `Compare-OrchFolderMachine`,
    `Compare-OrchTestSet`, `Compare-OrchTestDataQueue`, `Compare-OrchTestSetSchedule`,
    `Compare-OrchActionCatalog`.
  - **Tenant-scoped** (reference and difference are drives): `Compare-OrchRole`, `Compare-OrchUser`,
    `Compare-OrchMachine`, `Compare-OrchCredentialStore`, `Compare-OrchCalendar`,
    `Compare-OrchWebhook`.

  Each result is an `OrchComparison` with a Compare-Object `SideIndicator` — `<=` reference-only,
  `=>` difference-only, `==` equal (with `-IncludeEqual`), `<>` differing (carries a per-property
  `Differences` breakdown) — shown as a list grouped by `Path`, each row reporting `Name` and the
  difference-side `DifferenceName`. Uniform parameters: `-Name` (pos 0, mandatory, wildcards — `*` =
  whole folder), `-DifferencePath` (pos 1, mandatory), `-DifferenceName` (pos 2) for broadcast mode
  (compare every reference entity to one target even under a different name; a wildcard must resolve
  to one), named `-Path` / `-LiteralPath`, `-Property` (restrict; warns on unknown names),
  `-IncludeEqual` — all with tab-completion. `-UserMappingCsv` (Asset and User) maps reference user
  names across tenants. Secret-bearing comparisons warn that write-only values are never compared
  (Credential/Secret assets, bucket keys, machine/webhook secrets, credential-store config).
  Compared per entity: **Asset** value/scope/type, description, credential username, tags, per-user
  values; **Process**/**Queue** release/queue settings (queues add JSON schema + retry/retention);
  **Role** permission set; **Trigger**/**ApiTrigger**/**EventTrigger** schedule/invocation/connector
  settings; **Bucket** storage; **FolderUser**/**FolderMachine** per-folder assignments; **Machine**
  type/slots; **CredentialStore** type/connection; **Calendar** time zone/excluded dates;
  **Webhook** endpoint/enablement/events; **TestSet** source/enablement/coverage/case-count;
  **TestDataQueue** content schema; **TestSetSchedule** cron/zone/target; **ActionCatalog**
  encryption/retention/tags.
- **Set a folder's Description with `Set-ItemProperty`.** The Orchestrator drive provider now
  implements the property cmdlets for folders: `Set-ItemProperty <folder> -Name Description -Value
  '…'` updates the description (a folder's DisplayName is changed with `Rename-Item`, the only other
  editable field), `Get-ItemProperty <folder> [-Name Description]` reads it (and DisplayName), and
  `Clear-ItemProperty <folder> -Name Description` clears it. Backed by the existing folder PUT, which
  accepts changes to DisplayName and Description only. Tab-completion is wired for these on
  Orchestrator-drive paths: `-Name` completes `Description` and `-Value` completes the folder's
  current description so it can be edited in place (completion for every other provider is
  untouched).

### Fixed

- **`Rename-Item` handles `-NewName` like the FileSystem provider.** Renaming an Orchestrator
  folder (or a Test Manager project) with the form tab completion produces —
  `Rename-Item .\Shared .\Shared2` — named the item the literal `.\Shared2` instead of `Shared2`.
  The providers now strip a leading `.\` / `./`, allow a same-directory full path, and otherwise
  require a bare leaf — a `-NewName` that points elsewhere (e.g. `..\Shared2`, `sub\Shared2`) is
  rejected with a clear error rather than silently renamed in place, because Rename-Item renames
  in place and does not move (use `Move-Item` for that).
- **`Remove-Item` on a folder confirms based on the folder's actual contents.** Previously every
  folder deletion prompted "...has children and the Recurse parameter was not specified", even for
  empty folders (the provider reported children unconditionally). Now: an empty folder deletes
  without a prompt; a folder with subfolders gets PowerShell's standard "has children" prompt; and
  a folder that has no subfolders but does hold resources shows a content-aware confirmation
  listing the count of each resource type (processes, triggers, assets, buckets, queues, action
  catalogs) that will be removed — like the Orchestrator web delete dialog. `-Recurse` or `-Force`
  skips the resource prompt, and the counts are gathered only on the interactive path, so scripts
  incur no extra API calls.
- **`Move-Item` on a folder fails cleanly for a non-existent destination.** Moving a folder under a
  destination that doesn't exist threw a `NullReferenceException` (the destination lookup wasn't
  null-guarded); it now writes a clear ObjectNotFound error, and the moved folder's per-folder cache
  is invalidated to match `Remove-Item`.

### Documentation

- Reorganized the `docs/` guides so the number reflects reading order — Folder Operations and a new
  **AI Integration** guide now follow Getting Started, Migration moved to `50-`,
  and the incremental-cache guide was renamed **Logs, Jobs & Queues**. Consolidated Credentials &
  Secrets (CSV mechanics now link to the CSV guide), redrew the Licensing layer diagram in mermaid,
  and added bulk-CSV recipes for copying / moving / deleting / renaming folders and setting folder
  descriptions.

## [1.8.1] - 2026-06-06

### Changed

- **`Get-OrchLicense` now prints a readable summary by default.** Instead of dumping the
  raw `Allowed` / `Used` dictionaries and epoch dates, the default view shows
  `Licensed until`, `Subscription`, and a per-license-type **Usage** table
  (`Used / Allowed (Percent)`) — the same "Used of Allowed (%)" the Orchestrator license
  page shows per runtime type. Backing this are new helper properties: `Usage`
  (a `LicenseUsage[]` of `Type` / `Used` / `Allowed` / `Percent`, one row per type with
  `Allowed > 0`) and `ExpireDateLocal` / `GracePeriodEndDateLocal` (the epoch dates as
  `DateTime`). The raw `Allowed` / `Used` / `ExpireDate` fields are unchanged.
- **`Get-OrchLicenseRuntime`'s default table now mirrors the tenant license page.**
  Columns keep their property names except where the *value* is genuinely transformed to
  match the *License: &lt;type&gt;* screen, which then carry the web label — `Template`
  (the machine's `MachineName`, shown only for template machines) and `Robots` (`N/A` for
  template machines, otherwise `RobotsCount`). `IsLicensed` keeps its name but renders as
  a colored dot (green = licensed, orange = not). Columns auto-size. Previously the wide
  raw `MachineName` value pushed the rest of the columns off-screen.
- **`New-Item` on a Document Understanding drive emits the canonical project path.** The
  created project is now returned with its drive-qualified `FullName`, matching the
  provider's `Get-ChildItem` / `Get-Item` output.

### Fixed

- **`Get-OrchJobMedia` / `Export-OrchJobMedia` and `Get-OrchTestCaseAssertion` now use the
  shared HTTP pipeline.** The job-media and assertion-screenshot downloads were bypassing
  the central send chokepoint, so they missed silent token refresh on a 401, transient
  (429 / 503 / 504) retry with `Retry-After` backoff, and Ctrl+C cancellation. They now
  route through the same path as every other cmdlet.
- **Test Manager listings now page correctly.** The Test Manager paginated reads did not
  advance their offset, so a list longer than one page re-fetched the first page (returning
  duplicates and missing the later entries), and one non-paginated path could loop. They
  now advance per page and stop on the final page, returning complete, de-duplicated
  results.
- **An external-storage 401 during bucket file upload/download no longer drops your
  Orchestrator session.** Blob I/O now surfaces the storage error on its own instead of
  treating a storage 401 as an Orchestrator auth failure, which had cleared the cached
  token.
- **`Copy-OrchQueueItem` now rate-limits every batch, not just the first.** The 601 ms
  pause was measured from a single timestamp taken before the loop, so only the first
  100-item batch was delayed; large queues could trip the API rate limit. It is now
  reset per cycle. The output is unchanged — the successfully-copied source items,
  ready to pipe into `Remove-OrchQueueItem` for a copy-then-delete "move" (each queue
  item is a transaction, so an item moved to another queue/tenant must be removed from
  the source to avoid double-processing).
- **`Import-OrchQueueItem`'s output is now accurately documented.** The help claimed
  "no output on success", but the cmdlet returns the `BulkOperationResponse` (check
  `.Success`) on a successful add, `FailedQueueItem` objects for rejected rows, and
  `CSVParseError` objects when the CSV can't be parsed. The OUTPUTS section and
  `[OutputType]` now declare all three. No behavior change.
- **`New-OrchApiTrigger` / `Update-OrchApiTrigger` now work below ApiVersion 20.** The
  create/update payload always carried `RunAsCaller`, a recent Cloud-only HttpTrigger
  field absent from the on-prem swagger through v20. Strict servers reject the unknown
  field with `httpTrigger must not be null` (HTTP 400 — the body fails to deserialize), so
  API-trigger creation failed on on-prem Orchestrator (verified on 25.10.2 / ApiVersion
  17). `RunAsCaller` is now stripped below ApiVersion 20 — mirroring the existing
  `ProcessSchedule` version-field handling — while Cloud (ApiVersion 20+) still sends it.

## [1.8.0] - 2026-06-05

### Added

- **`-LiteralPath` on every folder-/drive-scoped cmdlet.** A literal
  (non-wildcard) counterpart to `-Path`, carrying `[Alias("PSPath")]` so it
  binds from the automatic `PSPath` note-property that `Get-ChildItem` /
  `Get-Item` attach to every item. `dir Orch1:\ -Recurse | Update-OrchProcess *
  -WhatIf` now targets each folder's own path with no `-Path`, and
  `dir | Select-Object PSPath | Export-Csv` round-trips through
  `Import-Csv | <cmdlet> -LiteralPath`. The provider-qualified PSPath form
  (`UiPathOrch\UiPathOrch::Orch1:\X`) is accepted by the path resolvers.

### Changed

- **BREAKING: the `Path` property has been removed from folder (`dir`) items.**
  A folder previously carried a `Path` that returned its *parent* directory;
  folders now follow the FileSystem-provider convention — a `dir` item exposes
  `FullName` (its own path) plus the automatic `PSPath`, and no `Path`. Scripts
  that read `(dir Orch1:\...).Path` (which returned the parent) should use
  `FullName` / `PSPath` for the folder's own path, or `Split-Path` for the
  parent. Content entities (assets, queues, jobs, …) are unaffected — their
  `Path` still names the containing folder.
- **BREAKING: `Get-OrchProductVersion` now returns camelCase property names**
  (matching the API), is cached per organization rather than per drive, and
  reports timestamps in local time. Scripts reading the previous PascalCase
  property names must update.
- **`New-PmRobotAccount` / `Set-PmRobotAccount`: `-Name` is now the primary
  parameter** (with `-UserName` kept as an alias), so a robot account is
  addressed by the same `-Name` as the rest of the cmdlet family and a
  `Get | Set` object pipe round-trips.
- **CSV multi-value columns now round-trip by a consistent rule.** A column that
  `-ExportCsv` writes as a single comma-joined cell (list attributes such as
  roles, group memberships, ExecutorRobots) is split back on import; an
  identity/selector column (Name, UserName, Path, …) is taken as a single value.
  Commas and wildcard metacharacters inside a value are escaped on export and
  restored on import, so they survive the round-trip.
- **`Remove-OrchMachine` and `Remove-OrchTestCase` delete in bulk.** Wildcard-,
  comma-, and CSV-specified targets are coalesced into one bulk-delete API call
  per folder instead of one call per item.
- **`-WhatIf` / `-Confirm` prompts read consistently** — ShouldProcess action
  strings are normalized to the `Verb Noun` convention across the module.

### Fixed

- **`Get-Item` on a folder now returns a drive-qualified `PSPath`.** It
  previously built `PSPath` from the fully-qualified name without the drive
  prefix (`UiPathOrch\UiPathOrch::\Autopilot`), so `Get-Item … | <cmdlet>
  -LiteralPath` lost the drive. It now matches `Get-ChildItem`
  (`…::Orch1:\Autopilot`).
- **`Get-Item` / `Get-ChildItem` on DU and TM projects now stamp the project's
  own drive-qualified path.** They previously emitted the bare shared cache
  object, so `(Get-Item Du1:\proj).FullName` could be empty or leak another
  drive's last value; each emit is now a per-drive stamped clone.
- **`Get-OrchLog`'s cache no longer accumulates duplicate rows when overlapping
  logs are fetched more than once.** Robot-log entries all arrive with `Id == 0`
  from the server, so the per-folder cache deduplicates by *value* — `Log`
  overrides `Equals`/`GetHashCode` across every field. A previous thread-safety
  change had swapped the backing `HashSet<Log>` for a `ConcurrentBag<Log>`,
  which silently dropped that value-dedup: re-running an overlapping
  `Get-OrchLog` query (or paging the same window again) re-appended the same
  rows, inflating the accumulated set that a no-filter `Get-OrchLog` prints. The
  set-backed store is restored, so identical re-fetches collapse to a single
  copy. The race the swap guarded against is not reachable for this cache — the
  only writer is `Get-OrchLog`, which fetches folders sequentially, and no
  completer or parallel path writes it.
- **Names containing a single quote no longer break OData queries** (the
  "O'Brien" problem). `$filter` string literals are single-quote-escaped and
  URL-encoded, and OData literals in function-import keys and `robotType` are
  escaped as well.
- **`New-PmRobotAccount` / `Set-PmRobotAccount` with several comma-separated
  names now create or update every one**, not just the first.
- **A group name or robot name containing a comma or wildcard metacharacter now
  round-trips** through `New-PmUser` and `New-`/`Set-PmRobotAccount`
  `-GroupName` / `-ExecutorRobots` CSV export and import; `UnescapeBackticks` no
  longer drops an escaped backtick.
- **The internal API-version value is published atomically**, avoiding a torn
  read under parallel requests.
- Hardened `Enable-`/`Disable-OrchLicenseRuntime` key escaping and the bucket
  client's HTTP initialization.

## [1.7.3] - 2026-06-04

### Changed

- **Identity lookups (Pm users / groups / robot accounts, …) now make about half the requests.**
  The three internal pagination loops were unified into one; the identity enumerator now stops
  on a short page like the others instead of always fetching an extra empty page, so a typical
  (small) identity result is one request instead of two. The shared loop also derives the page
  size from the request rather than a hardcoded literal.
- **Ctrl+C now interrupts an in-flight request.** A long or stalled HTTP call (pagination,
  a copy, a raw `Invoke-OrchApi`) could previously be interrupted only between calls; the
  single HTTP path now cancels the in-flight send — and any retry backoff — on Ctrl+C, so
  a hung endpoint no longer blocks for up to the request timeout.
- **Transient failures and expired tokens now recover automatically.** The single HTTP
  path retries `429` / `503` / `504` with capped exponential backoff (honoring a server
  `Retry-After`), and on a `401` it re-authenticates and retries once, so a token that
  expired or was rotated mid-operation recovers without surfacing an error. If a freshly
  issued token is still rejected — a genuinely broken credential — an auth circuit breaker
  trips so the rest of the operation fails fast instead of re-authenticating and retrying
  per item; it resets on `Import-OrchConfig`.
- **`Copy-Item -Recurse -WhatIf` now previews every subfolder, not just the top one.**
  A recursive `-WhatIf` used to print a single `Copy Folder` line for the folder you
  named; it now walks the whole source tree and prints one line per folder, each naming
  where that folder would be copied (e.g. `Item: 'Orch1:\A\Sub' Destination:
  'Orch1:\Shared\A'`). The actual copy and a declined `-Confirm` are unaffected.
- **A root-to-root `copy` reports tenant-entity counts and warns when folders are skipped.**
  `copy Source:\ Destination:\` now shows how many of each tenant-level entity would be
  copied — e.g. `Copy Library` on `Item: 'Source:\* (43)'` instead of a bare `*` — visible
  under `-WhatIf` / `-Confirm`. And because a root copy without `-Recurse` copies no folders,
  it now warns (`Copying tenant-level entities only. N folder(s) and their entities are not
  copied without -Recurse.`) so the omission isn't mistaken for an empty tenant.
- **Copying a personal workspace with no counterpart in the destination now warns with
  guidance instead of erroring.** A recursive root copy (`copy Source:\ Destination:\
  -Recurse`) used to emit an error for each source personal workspace the destination
  hadn't opened yet — including under `-WhatIf`, where erroring during a preview is
  wrong. It now writes a warning explaining that a personal workspace must be opened
  ("start exploring") in the Orchestrator web UI on **both** tenants (the API cannot do
  this) before it can be copied, then continues with the rest of the copy.

### Fixed

- **`ConvertTo-Json` of a tag nested beyond `-Depth` no longer serializes it as a string.**
  `Tag` overrode `ToString()` to return `"DisplayName=DisplayValue"`, which `ConvertTo-Json`
  emitted verbatim for any tag past the `-Depth` cut (instead of the structured object / the
  usual truncation marker). The override is removed; the `DisplayName=DisplayValue` form used
  by tag columns in `-ExportCsv` is preserved via an explicit formatter.
- **A `401` mid-session no longer wedges the cache against a recoverable token.** When an
  access token expired or was rotated server-side, the resulting `401 Unauthorized` was
  cached as a "deterministic" failure, so every later read on that cache slot re-threw the
  stale `401` *before* the session could re-authenticate — leaving the drive stuck until
  `Clear-OrchCache` / `Import-OrchConfig`. A `401` is now treated as recoverable (never
  cached), so the next call re-authenticates with a fresh token and continues.
- **`Copy-Item -WhatIf` / `-Confirm` now names the destination when copying a bucket.**
  The bucket copy's `ShouldProcess` message listed only the source
  (`Copy Bucket` on `Orch1:\Shared\MyBucket`), unlike every other entity, which shows
  `Item: '<source>' Destination: '<destination>'`. Buckets now use the same shape, so
  a `-WhatIf` / `-Confirm` line says where the bucket would be copied to. Affects
  `Copy-OrchBucket` and bucket copies done by `copy -Recurse`.

## [1.7.2] - 2026-06-03

### Added

- **`New-PmRobotAccount`** — creates a robot account, erroring if one with the
  name already exists (strict create, like `New-Item`); the existing-account
  counterpart of the create-or-update `Set-PmRobotAccount`. It shares all
  parameters and the create path with `Set-PmRobotAccount` (only the
  already-exists case differs). `-GroupName` sets the new account's initial
  groups, so `Get-PmRobotAccount -ExportCsv` round-trips through it. To add or
  remove individual group memberships of an *existing* robot account, prefer
  `Add-`/`Remove-PmGroupMember -Type DirectoryRobotUser` (additive).
- **`Get-`/`Set-`/`Copy-PmUserPreference`** — read, write and migrate **your own**
  organization-level portal preferences (theme, language, ...) via the identity
  `Setting` API as generic `-Key` / `-Value` pairs. Preferences are personal, so the
  cmdlets always act on the connected user (there is no `-UserName`); they require a
  non-confidential application or PAT and skip — with an error — any drive connected
  with a confidential application (which has no user). `Get-PmUserPreference -ExportCsv`
  writes `Path,Key,Value`, which round-trips through `Import-Csv | Set-PmUserPreference`
  (rows for the same drive are coalesced into one request). `Copy-PmUserPreference
  -Destination` copies your settings to yourself in another organization (the identity
  user is resolved per organization). `-Key` tab-completes the known portal keys, and
  `-Value` adapts to the chosen `-Key` (e.g. `UserLanguage.Language` lists
  `ja`, `en`, … with friendly labels); completions insert the raw value, so the
  friendly names never reach the command or CSV. Reads are cached per
  organization and key (invalidated when `Set-`/`Copy-PmUserPreference` writes that
  key). The output groups under a per-user header (`User: <drive>\<user>`); the
  `UserLanguage.Date` timestamp is shown as a local date/time for readability, while
  the stored value stays the raw string so CSV round-trips.
- **`Get-`/`Set-`/`Copy-PmNotificationSubscription`** — read, change and migrate **your own**
  notification subscriptions (which events notify you, and by which delivery mode)
  via the notification service. `Get-PmNotificationSubscription` lists one row per
  `(topic, mode)` — publisher, topic group, name, `Mode` (`InApp` / `Email`) and
  whether you're subscribed — grouped by publisher; `-Publisher` / `-Mode` filter and
  `-IncludeHidden` reveals non-visible topics. `Get-PmNotificationSubscription -ExportCsv`
  writes `Path,Publisher,Group,Topic,DisplayName,Mode,IsSubscribed`, which round-trips
  through `Import-Csv | Set-PmNotificationSubscription`. `Set-PmNotificationSubscription
  -Topic <name|guid> -Mode <InApp|Email> -Subscribed <true|false>` toggles a subscription
  (topic names are resolved per drive); rows for the same drive are coalesced into one
  request, so `Get-… | … | Set-…` round-trips. `Copy-PmNotificationSubscription
  -Destination` migrates your subscriptions to yourself in another organization, matching
  topics by name (their GUIDs differ per org) and skipping topics/modes a destination
  doesn't offer and mandatory topics. Self-only: the service uses the token's user, so
  there is no `-UserName`. Automation Cloud only.

### Changed

- **`Copy-OrchTestDataQueue` (and `copy -Recurse` of test data queues) now copies
  items whose data predates a schema change.** The destination queue is created with
  its schema's top-level `required` list removed so items that omit a now-required
  field are accepted, then the original schema is restored once the items are uploaded —
  the destination ends up identical to the source (required enforced for new items,
  legacy items intact). Items are also uploaded in batches with a per-item fallback:
  when a bulk batch is rejected for a content-schema violation (`409 Conflict`) each
  item is retried individually so one bad row is reported on its own instead of
  failing the whole queue; any other failure (auth / not-found / transient) is
  reported once and stops the copy instead of retrying every row. Large queues no
  longer risk a single over-size request.
- **`Import-OrchTestDataQueueItem` now uploads in batches with a per-item fallback.**
  Previously every row was POSTed in a single bulk call, so one malformed row failed
  the whole file. Now a batch rejected for a content-schema violation (`409 Conflict`)
  is retried one item at a time — the good rows still land and only the bad rows are
  reported — while any other failure (auth / not-found / transient) is reported once
  and stops the import rather than flooding the caller (same strategy as
  `Copy-OrchTestDataQueue`).
- **The browser sign-in ("Connected") page lists the Document Understanding / Test
  Manager drives too.** When `Import-OrchConfig` mounts the `…Du:` / `…Tm:` shadow
  drives alongside an Orchestrator drive (i.e. when the drive's scope includes Du. /
  TM. scopes), the page now shows them as well — e.g. `Mounted as Orch1:, Orch1Du:,
  Orch1Tm:` — instead of just the Orchestrator drive.

## [1.7.1] - 2026-06-02

### Changed

- **`-MachineRobots` matches robot / machine / session names exactly
  (case-insensitive) rather than as wildcards.** A trigger binding is a precise
  assignment, and a robot user name is domain-qualified (`domain\user`) where
  the `\` was previously mis-read as a wildcard escape — so the
  serialized/displayed value didn't round-trip back in. List multiple bindings
  as explicit array elements instead of a `*` pattern. Affects
  `New-`/`Update-OrchTrigger` and `New-`/`Update-OrchApiTrigger`.
- **`Copy-Orch*` `-Recurse` now mirrors the source tree, creating missing
  destination subfolders on demand** instead of erroring
  `… does not exist` and skipping them. Created folders are plain modern
  folders with no package feed. The destination root must still exist, and
  folders **directly under the tenant root are not auto-created** — a
  top-level folder's package-feed setting can't be inferred from the source,
  so create those explicitly. `-WhatIf` previews each `New Folder` plus the
  copy into it. Affects `Copy-OrchActionCatalog`, `Copy-OrchApiTrigger`,
  `Copy-OrchAsset`, `Copy-OrchBucket`, `Copy-OrchFolderMachine`,
  `Copy-OrchFolderUser`, `Copy-OrchProcess`, `Copy-OrchQueue`,
  `Copy-OrchQueueItem`, `Copy-OrchTestDataQueue`, `Copy-OrchTestSet`,
  `Copy-OrchTestSetSchedule`, and `Copy-OrchTrigger`. (`Copy-OrchPackage` /
  `Copy-OrchLibrary` are excluded — packages and libraries have restricted
  placement.)

### Deprecated

- **`Set-PmRobotAccount`'s `GroupName0`–`GroupName9` parameters / CSV columns
  are deprecated** in favour of a single comma-separated `GroupName` column.
  `Get-PmRobotAccount -ExportCsv` now writes that one `GroupName` column (and is
  no longer capped at 10 groups per robot); `Import-Csv | Set-PmRobotAccount`
  reads it through the existing `-GroupName` parameter. CSVs produced by older
  versions (the numbered columns) still import, now with a one-time deprecation
  warning — re-export to migrate.

### Fixed

- **`New-`/`Update-OrchTrigger` and `New-`/`Update-OrchApiTrigger`
  `-MachineRobots` now resolve robot accounts and modern folder-user-bound
  robots**, not just users with a classic Unattended Robot configured. The resolver matched the supplied user name only
  against `User.UnattendedRobot.UserName` and read the RobotId from there, so a
  robot account — or any robot whose identity lives on `RobotProvision` or the
  account login — failed to resolve: the trigger was saved with the MachineId
  but no RobotId, and a `… is not configured as Unattended Robot` warning was
  emitted. It now matches the same merged robot view the read side already uses
  (`Robot.Username` = `UnattendedRobot.UserName ?? RobotProvision.UserName`,
  with a fallback to the account login `Robot.User.UserName`) and takes the
  RobotId from the matched robot, so the binding is sent in full. All four
  cmdlets share one resolver, so all are fixed. `-MachineRobots` tab-completion
  is now consistent across them — `New-*` list the folder's available robots
  (including robot accounts and modern robots, previously omitted) and
  `Update-*` show the trigger's current binding. `Get-OrchTrigger` /
  `Get-OrchApiTrigger` now render each MachineRobots entry in the same one-line
  JSON shape that `-MachineRobots` accepts, so a displayed binding pastes
  straight back.
- **`Add-OrchUser` now succeeds against older Orchestrator (e.g. 22.10, which
  reports API version 15).** The `POST /odata/Users` body omitted `UpdatePolicy`
  (which older Orchestrator requires) and always sent
  `NotificationSubscription.Export` (added in API version 16, so absent on older
  servers — which strict-bind and reject the unknown field); either caused the
  request to be rejected with a bare `The input was not valid.` It now defaults
  `UpdatePolicy` to `{ Type = "None" }` when the caller specifies no update policy
  (only at API version &gt;= 15, where `UserDto` has the field), and drops
  `Export` at API version &lt; 16 — version boundaries confirmed against the
  per-version `UserNotificationSubscription` / `UserDto` swagger schemas. The
  existing `RateLimitsDaily` / `RateLimitsRealTime` stripping (added in API
  version 18) is unchanged.

### Performance

- **`Copy-Orch*` resolves the destination calendar from the cached calendar
  list** instead of re-fetching the whole tenant calendar list once per copied
  trigger (cross-tenant copies of triggers bound to a calendar).

## [1.7.0] - 2026-06-01

**Breaking change.** Renames the Platform Management license **operation**
cmdlets to a uniform `<Verb>-Pm{Group,User}License` shape, so a
`Get-Pm{Group,User}License -ExportCsv` round-trips into the matching
`Add-Pm{Group,User}License`. No aliases are kept — the old names are gone;
update any scripts that use them.

### Changed

| Old name | New name |
|---|---|
| `Get-PmLicensedGroup` | `Get-PmGroupLicense` |
| `Add-PmLicenseToPmLicensedGroup` | `Add-PmGroupLicense` |
| `Remove-PmLicenseFromPmLicensedGroup` | `Remove-PmGroupLicense` |
| `Remove-PmAllocationFromPmLicensedGroup` | `Remove-PmGroupLicenseAllocation` |
| `Get-PmLicensedUser` | `Get-PmUserLicense` |
| `Add-PmLicenseToPmLicensedUser` | `Add-PmUserLicense` |
| `Remove-PmLicenseFromPmLicensedUser` | `Remove-PmUserLicense` |

The entity-delete cmdlets `Remove-PmLicensedGroup` and `Remove-PmLicensedUser`
(which drop a group/user from the licensed set entirely) and the read-only
`Get-PmLicense`, `Get-PmLicenseAllocation`, `Get-PmLicenseInventory`, and
`Get-PmLicenseContract` reference cmdlets are unchanged. Cmdlet behavior,
parameters, and output are otherwise identical — only the names changed. The
`FullyQualifiedErrorId` values these cmdlets emit on error were also aligned to
the new names (e.g. `AddPmUserLicenseError`).

## [1.6.2] - 2026-06-01

Adds `Move-Orch{Asset,Bucket,Queue}` for relocating an entity between folders
in one drive, and `Get-PmLicensedUser -ExportCsv` to complete the licensed-user
CSV round trip. Plus ShouldProcess wording cleanup and a CSV documentation pass.

### Added

- **`Move-OrchAsset` / `Move-OrchBucket` / `Move-OrchQueue`** — relocate an
  entity from one folder to another within the same tenant drive. An
  asset/bucket/queue is a single tenant-level entity surfaced into folders via
  the share endpoint; the move issues one atomic `ShareToFolders` request
  (`toAdd=[destination]`, `toRemove=[source]`) so the entity leaves the source
  and stays a first-class entity in the destination — keeping its Id and its
  data (asset value, queue items, bucket Identifier/storage). It is a true move
  of the one entity, not a copy. Same-drive only (a cross-drive destination is
  an error pointing at `Copy-Orch*`). `-Destination` is a single folder (a
  wildcard must expand to exactly one). With `-Recurse` the source tree is
  mirrored under the destination — an entity in a subfolder lands in the
  matching subfolder (created on demand as a plain modern folder, no package
  feed), not flattened into the destination root — and `-WhatIf` previews the
  folder creations and the moves in execution order.
- **`Get-PmLicensedUser -ExportCsv` / `-CsvEncoding`** — export the licensed
  users as one row per (user, license) with `Path` / `UserName` / `License`
  columns, round-tripping into `Add-PmLicenseToPmLicensedUser`
  (`Import-Csv ... | Add-PmLicenseToPmLicensedUser`). The `UserName` column
  binds to the Add cmdlet's `-Email` parameter via its `-UserName` alias; the
  License Accountant API returns an empty email and carries the login in the
  name field, so the column is `UserName`. Orphaned license rows (licenses not
  tied to a directory user) are excluded, since they can't be reassigned on
  import. This mirrors the `Get-PmLicensedGroup -ExportCsv` round trip.

### Changed

- **ShouldProcess wording uses plain verbs, no glyphs.** `Move-Orch*` prints
  `Move <Entity> to <folder>` (not `→`), and `Add-Orch*Link` /
  `Remove-Orch*Link` print `Add/Remove <Link> to/from <folder>` (was
  `→` / `✗`). These were the only cmdlets using arrow glyphs in their
  `-WhatIf` / `-Confirm` text; they now match the plain-verb convention used
  everywhere else, including the existing `Move-OrchFolderUser`. The link
  cmdlets' help `-WhatIf` examples were corrected to match.

### Docs

- **CSV Export & Import guide** clarifies that importing is **additive** —
  none of the import verbs treat the CSV as the desired full state, so removing
  a row never deletes the corresponding entity (use the matching `Remove-`
  cmdlet). Added a **Bulk Delete via CSV** section (a cmdlet needs no
  `-ExportCsv` of its own to join a CSV workflow) and a **snapshot / restore**
  example (record enabled triggers, disable all, re-enable only those).
- **`Get-PmLicensedUser` help** documents `-ExportCsv`; **`Get-PmLicensedGroup`
  help** was corrected to describe the shipped `-ExportCsv` (group-level
  `Path`/`GroupName`/`License` rows round-tripping into
  `Add-PmLicenseToPmLicensedGroup`) instead of the pre-1.6.1 allocation CSV.
- `Enable-OrchTrigger` / `Disable-OrchTrigger` help now links to the CSV guide.

### Tests

- Integration Pester for `Move-Orch*` (relocate, value/items/Identifier
  preserved, `-WhatIf`, same-folder no-op, `-Recurse` mirroring) and for
  `Get-PmLicensedUser -ExportCsv` (columns, orphan exclusion, round trip);
  xUnit shape tests for the Move cmdlets.

## [1.6.1] - 2026-05-31

A round-trip and resolution fix for the Platform Management license-group
cmdlets, plus a stack of hardening fixes from a code-quality pass.

### Fixed

- **`Get-PmLicensedGroup -ExportCsv` → `Add-PmLicenseToPmLicensedGroup`
  round trip.** The export previously emitted member-oriented rows that
  bound to no `Add-PmLicenseToPmLicensedGroup` parameter, so the CSV could
  not be re-imported to assign licenses. It now emits one row per
  *(group, license)* with `Path` / `GroupName` / `License` columns matching
  the cmdlet's parameters (`License` is the friendly bundle name).
  **This changes the exported CSV layout** from the prior member columns.
- **`Add-PmLicenseToPmLicensedGroup` group and license resolution.** Group
  names were matched by directory-search prefix, so a request for `GroupA`
  could also hit `GroupA2`; they are now matched exactly (wildcards still
  honored). License names were matched against an API field that is empty on
  the live server, so a friendly name silently resolved to nothing; they are
  now resolved through the bundle catalog (friendly name *or* raw code).
  Pipeline rows are aggregated by group name (case-insensitive) so multiple
  rows for one group merge into a single atomic-replace update instead of
  clobbering each other.
- **Argument completers no longer leak exceptions into `<Tab>`.** A transient
  auth / HTTP failure (or a cached error) during tab completion previously
  surfaced as a raw error in the prompt; completion now degrades to "no
  matches" while still propagating cancellation.
- **Token refresh no longer pins a stale token.** A token endpoint returning
  `200` without an `access_token` would advance the expiry behind an
  unchanged Bearer header; the session now fails / forces re-authentication.
- **HTTP error-response bodies are capped in exception messages** (8 KB), so
  a large non-JSON error payload can no longer flood `Start-Transcript` /
  CI logs.
- **`Get-Orch{Asset,Bucket,Queue}Link` survives an unexpected per-item
  failure.** Orchestrator-side errors were already reported per item and the
  run continued, but a non-`OrchException` fault while draining one result
  (e.g. an `IOException` from writing a CSV row) would abort the whole
  cmdlet; such faults now become a non-terminating error for that item and
  the remaining items still process. `Ctrl+C` cancellation still stops the
  run promptly.
- **`Enable-/Disable-OrchEventTrigger` reported a copy-pasted error id.** A
  drive-level failure surfaced with `FullyQualifiedErrorId` `GetApiTriggerError`
  (left over from the API-trigger cmdlet); it now correctly reports
  `GetEventTriggerError`.

### Changed

- **`Add-PmLicenseToPmLicensedGroup` `-License` tab completion** now lists
  only licenses the group does **not** already hold. For multiple groups
  (wildcard or comma-separated `-GroupName`) it offers the union of each
  group's available licenses minus only those held by *every* named group.
- **`Set-OrchLocation` raises proper error records when the module can't be
  resolved.** A missing module (`Set-OrchLocation NoSuchModule`) or an
  ambiguous wildcard match used to surface a bare `InvalidOperationException`;
  it now throws a terminating `ErrorRecord` with a specific id
  (`ModuleNotFound` / `AmbiguousModuleName`) and category, so the failure is
  catchable and self-explanatory.

## [1.6.0] - 2026-05-30

Adds the `PmLicensed*User` cmdlet family, an `Add-OrchFolderUser
-Domain` escape hatch for EntraID-federated OnPrem tenants, and CSV
import for queue / test data queue items. Tighter per-cmdlet warning
scoping plus a stack of asset / auth / Copy-Orch* fixes.

### Added

- **`Add-PmLicenseToPmLicensedUser`** — allocate one or more user-bundle
  licenses to a Platform Management user. Atomic-replace PUT against the
  License Accountant API; the cmdlet merges with the user's existing
  bundles and submits one request per user per drive, so multiple
  `-License` values for the same user fold into a single round trip.
- **`Remove-PmLicenseFromPmLicensedUser`** — strip one or more bundles from
  a Platform Management user. Mirror of the Add cmdlet using the same PUT
  endpoint with the user's current bundle set minus the matched codes;
  `-License *` empties the bundle list (the row remains as "No license").
- **`Remove-PmLicensedUser`** — drop the licensed-user row entirely,
  including the empty-bundle rows left behind by
  `Remove-PmLicenseFromPmLicensedUser <user> *`. Batched DELETE per drive
  (N users = 1 round trip).
- **`Add-OrchFolderUser -Domain <name>`** — opt-in override for the
  directory Search call's `domain=` parameter. Required for EntraID-
  federated OnPrem tenants where the default `autogen` is rejected with
  "An unknown failure has occurred" (the web UI's Domain dropdown supplies
  values like `frc`, `root`). Affects both Robot resolution and the
  AssignDomainUser payload; safe to omit on Automation Cloud and
  non-federated OnPrem (behavior is byte-for-byte identical to v1.5.3).
- **CSV import for `Import-OrchQueueItem` and `Import-OrchTestDataQueueItem`**
  — load queue / test data queue items from a CSV file, matching the
  Orchestrator web "Upload Items" behavior: web-parity 15,000-row cap and a
  shared multi-line CSV parser (quoted fields may span lines). Test data
  queue values are coerced per the queue's schema (integer/number
  invariant-parsed, strings preserved).

### Fixed

- **`Add-OrchFolderUser` routed to the wrong endpoint on OnPrem.** The
  cmdlet was choosing the OData operation by `ApiVersion`, but
  `AssignDirectoryUser` is Cloud-only — OnPrem 22.10 / 23.4 / 25.10 all
  expect `AssignDomainUser` regardless of API version. Route by `IsCloud`
  instead; honor the directory's `domain` value (where the lookup returns
  one) in the assignment payload.
- **`Get-OrchAsset -ExportCredentialCsv` corrupted output for values
  containing commas / quotes / newlines.** Username, store, and free-form
  fields were emitted without CSV escaping, so round-trips through
  `Import-Csv | Set-OrchCredentialAsset` could shift values across
  columns. Every field now goes through `EscapeCsvValue`; covered by
  `CredentialCsvRoundTripTests`.
- **`Set-OrchAsset` invalid `-ValueType` error didn't explain positional
  binding.** Users hitting "ValueType 'foo' is invalid" couldn't tell why
  their first positional argument was being read as `-ValueType` — the
  error now spells out the positional order
  (`Set-OrchAsset <ValueType> <Name>`) and points at `-Name` if the user
  meant an asset name.
- **`Invoke-OrchApi -Body` failed on PSObject inputs.** Piping
  `ConvertTo-Json` output (a PSObject-wrapped string) directly tripped
  `System.Text.Json` object-cycle detection. The cmdlet now unwraps to
  `.BaseObject` before serialization.
- **`Copy-Orch*` emitted mismatched `FullyQualifiedErrorId` strings.** The
  error IDs didn't match the cmdlet they came from, so scripts filtering
  on `ErrorRecord.FullyQualifiedErrorId` couldn't trap them reliably.
  Fixed across `Copy-OrchQueueItem`, `CopyTestSet`, `CopyTestSetSchedule`,
  `CopyTrigger`.
- **`PathInfoComparer` violated the `Equals` / `GetHashCode` contract.**
  Equal instances could return different hash codes, breaking hash-based
  collections; now derives both from the same canonical form and guards
  against null.
- **Token expiry hard-coded 1h instead of honoring `expires_in`.** The
  IdP-reported lifetime is now parsed (JSON number or quoted-numeric
  string) and used directly; 1h fallback kept for PAT / user-password
  flows that don't report a lifetime. Prevents a too-late refresh / 401
  on Automation Suite / OnPrem identities with shorter policies.
- **PKCE listener hung indefinitely when the browser landed on an
  Identity error page.** Added a 3-minute backstop so CI / automation
  contexts can't deadlock on a never-arriving redirect; surfaces an
  actionable terminating error pointing at `Resolve-OrchAuthError`.
- **Discover `ApiVersion` from the `api-supported-versions` response
  header.** Replaces the post-auth `GetActivitySettings` round trip with
  a free read from any API response. Settings-based detection stays as
  defense in depth (guarded by `ApiVersion is null`, so the two paths
  converge).
- **Cmdlets emitted unrelated drives' PendingWarning.**
  `OrchestratorPSCmdlet.BeginProcessing` walked every registered drive,
  so a routine cmdlet on `Orch1:` could surface
  `WARNING: ... 'local:\'` lines that the user wasn't operating on.
  Filter to drives the cmdlet actually targets (current location +
  bound `-Path` / `-Destination`) via a virtual `GetTargetDriveNames()`
  hook with a smart default covering the two dominant conventions.

### Docs

- **Help md for the three `PmLicensed*User` cmdlets** added.
- **`Remove-Orch*` documentation pass**: `-Path` pipeline binding,
  no-prompt default, `-WhatIf` preview-then-re-run workflow, and CSV
  round-trip examples for Library / Package / QueueItem / BucketItem.
  Factual corrections to `Remove-OrchQueue`, `Remove-OrchTask`,
  `Remove-OrchQueueItem`, and the three `Remove-Orch*Link` cmdlets'
  `-WhatIf` operation strings.

## [1.5.3] - 2026-05-21

Adds `New-OrchWebhook` and `Get-OrchTestSetDetail`, extends `-ExportCsv`
to more `Get-Orch*` cmdlets, batches `Add-Orch*Link`, trims
`New-/Update-OrchApiTrigger` to the parameters the web form uses, and
unifies the three link output types into one.

### Breaking

- **`Get-Orch{Asset,Bucket,Queue}Link` now output one `EntityLink`** (was
  `AssetLink`/`BucketLink`/`QueueLink`); the per-type id field is unified to
  `Id`. CSV columns (`Path`/`Name`/`Link`) are unchanged, so CSV
  round-trips still work — only scripts using the old type names or a
  per-type id (`$x.AssetId`) need updating.

### Added

- **`New-OrchWebhook`** — the missing New- counterpart to
  `Update-OrchWebhook` (POST `/odata/Webhooks`).
- **`New-/Update-OrchWebhook -Events`** — subscribe to specific event types
  (`string[]`, wildcards, expanded against `Get-OrchWebhookEventType`);
  round-trips through a new `Events` CSV column.
- **`Get-OrchTestSetDetail`** — per-item GET returning populated
  `Packages[]` / `TestCases[]`, so `Get-OrchTestSetDetail X | New-OrchTestSet`
  clones the contents (the LIST `Get-OrchTestSet` returns empty arrays).
- **`-ExportCsv` / `-CsvEncoding`** on `Get-OrchWebhook`,
  `Get-Orch{Asset,Bucket,Queue}Link`, `Get-OrchTestDataQueue`, and
  `Get-OrchActionCatalog` — columns match the corresponding write cmdlet so
  `Import-Csv | New-/Add-` round-trips.

### Changed

- **`Add-Orch{Asset,Bucket,Queue}Link` batch by entity** — one
  `ShareToFolders` call per (source folder, entity) instead of one per CSV
  row. The call is all-or-nothing: if any target folder is denied
  (errorCode 1017) nothing is added for that entity, and the cmdlet names
  the entity and folders so the offending CSV row can be fixed.

### Fixed

- **`New-/Update-OrchApiTrigger -CallingMode`** now lists `LongPolling`
  (was only `AsyncRequestReply` / `FireAndForget`).
- **`OrchException`** surfaces readable text from bulk
  (`result.errors[].description`, e.g. "Username 'x' is already taken.") and
  ABP (`error.details` string) error envelopes instead of dumping raw JSON.
- **`-ExportCsv` / `-CsvEncoding` help** added where `Get-Help` listed
  neither (ActionCatalog, TestDataQueue, Webhook, the link cmdlets).

### Removed

- **`New-/Update-OrchApiTrigger` parameters trimmed to the web "API
  trigger" form's set.** Dropped the callback group (`CallbackMode`,
  `SuccessCallbackUrl`, `FailureCallbackUrl`, `Secret`, `AllowInsecureSsl` —
  `CallbackMode` is read-only, the rest inert for API triggers) and the job
  extras (`JobPriority`, `RunAsMe`, `TargetFramework`,
  `RequiresUserInteraction`, `JobFailuresGracePeriodInHours`). The fields
  stay on the entity (`Get` output) and leave `Get-OrchApiTrigger -ExportCsv`.

### Internal

- `Test-OrchShortenScope` (never exported) retired into a unit test;
  link/fixture round-trip Pester coverage and an error-message extraction
  corpus test added. Gates: build clean, 586 unit + 336 live Pester pass.

## [1.5.2] - 2026-05-21

`New-OrchTestSet` becomes fully usable. v1.5.1 shipped the cmdlet
without exposing the `Packages[]` / `TestCases[]` fields the server
requires, so standalone creation always failed with errorCode 3204.
v1.5.2 adds the parameters and live-verifies the full create cycle on
the yotsuda tenant (TestSet Id 56588, TestCaseCount 2 round-trip).

### Added

- **`New-OrchTestSet -Packages` and `-TestCases`** — typed
  `TestSetPackage[]` / `TestCase[]` arrays. Both accept
  ValueFromPipelineByPropertyName so pipeline-bound TestSet objects
  flow through. Pass empty/null to keep the previous v1.5.1
  "barebones rejected by server" shape; supply both to actually
  create something the server accepts.

### Changed

- **`New-OrchTestSet` re-fetches via GetForEdit after Create.** The
  POST response and the LIST GET both return TestSet rows with the
  Packages and TestCases collections empty (only the per-item
  `GetForEdit` endpoint populates them). The cmdlet now calls
  GetForEdit once after Create so the emitted output reflects the
  actual stored arrays — `Packages=1 TestCases=2` instead of
  `Packages=0 TestCases=0` for the same just-created entity.

- **`New-OrchTestSet.md` help** rewritten to drop the v1.5.1
  "barebones rejected; pipe from Copy" advice (which was misleading —
  pipeline-from-Get does NOT carry the arrays because the LIST
  endpoint omits them) in favour of the actually-working explicit
  `-Packages` / `-TestCases` path, with a worked example against a
  test automation package.

### Live verification

  New-OrchTestSet (explicit Packages + TestCases)  PASS (Id 56588, TestCaseCount 2)
  New-OrchTestSetSchedule                          cmdlet path verified;
                                                   tenant rejected with
                                                   "Test set schedule creation
                                                   ...not allowed for this
                                                   tenant" — server-side
                                                   feature flag, out of cmdlet
                                                   scope. Payload construction
                                                   and TestSetName→Id
                                                   resolution confirmed by the
                                                   reaching-server error.

## [1.5.1] - 2026-05-21

CSV-driven workflow + wire-shape parity release. Closes six
`Copy-Orch* / Get-Orch* / Remove-Orch*` cmdlets that were missing
their `New-` counterparts and adds the first `Update-Orch*` for the
HttpTrigger surface. `Get-OrchApiTrigger -ExportCsv` round-trips
cleanly into `New-OrchApiTrigger` / `Update-OrchApiTrigger`. Two
serialize / payload bugs surfaced by live dev-tools captures (yotsuda
tenant) are fixed in the shared helper so every cmdlet that touches
HttpTriggers or trigger MachineRobots benefits.

### Added

- **`New-OrchApiTrigger`** — wraps POST `/odata/HttpTriggers`. Full
  TriggerBase + HttpTrigger field surface (Name, Release, Method, Slug,
  CallingMode, AllowInsecureSsl, RunAsCaller, JobPriority, RunAsMe,
  RuntimeType, TargetFramework, ResumeOnSameContext, RequiresUserInteraction,
  StopStrategy, StopJobAfterSeconds / KillJobAfterSeconds,
  AlertPendingJobAfterSeconds / AlertRunningJobAfterSeconds,
  RemoteControlAccess, ConsecutiveJobFailuresThreshold /
  JobFailuresGracePeriodInHours, InputArguments, MachineRobots).
  Defaults `Tags=[]`, `MachineRobots=[{}]` (placeholder), and
  `Slug=Name` when those parameters are omitted — the server returns a
  generic 500 `An error has occurred.` if any of the three is absent
  from the POST body.

- **`Update-OrchApiTrigger`** — wraps PUT `/odata/HttpTriggers({id})`
  where id is the GUID `HttpTrigger.Id`. Mirrors the New surface plus
  `-NewName` (rename). Uses dirty-detection (no PUT if every passed-in
  value already matches server state) and re-fetches the trigger after
  PUT so the cmdlet output reflects post-update state.

- **`Get-OrchApiTrigger -ExportCsv` / `-CsvEncoding`** — emit every
  API trigger reachable under the target path as a CSV whose column
  names match `New-OrchApiTrigger` / `Update-OrchApiTrigger`
  parameters. ReleaseKey is resolved to Release Name on emit so the
  CSV is human-editable; MachineRobots is serialised via the existing
  shared helper, preserving binding identity through the round-trip.

- **`New-OrchTestSet`** — wraps POST `/odata/TestSets`. Known
  limitation: the wrapped endpoint rejects barebones calls with
  errorCode 3204 (`Test Set is empty. It should have at least one
  package and one test case.`); standalone creation needs Packages[]
  and TestCases[] which aren't yet exposed as parameters — pipe a
  complete TestSet from `Copy-OrchTestSet` until standalone-creation
  parameter expansion lands.

- **`New-OrchTestSetSchedule`** — wraps POST `/odata/TestSetSchedules`.
  Mandatory `-TestSetName` resolves to TestSetId at submit time.
  CronExpression defaults to every-minute; TimeZoneId defaults to the
  local time zone.

- **`New-OrchTestDataQueue`** — wraps POST `/odata/TestDataQueues`.
  Defaults `-ContentJsonSchema` to `{}` (empty schema = any value)
  when omitted; the server returns 400 `The ContentJsonSchema field
  is required.` without that field.

- **`New-OrchActionCatalog`** — wraps POST
  `/odata/TaskCatalogs/UiPath.Server.Configuration.OData.CreateTaskCatalog`.
  External noun matches the in-product UI label; the wire entity is
  the legacy `TaskCatalog`.

- **PlatyPS help md** for each of the six new cmdlets, plus expanded
  `Get-OrchApiTrigger.md` covering `-ExportCsv` / `-CsvEncoding` and
  the CSV-roundtrip workflow.

### Changed

- **`HttpTrigger` entity** gains `RunAsCaller` (bool) and `Key`
  (string), both confirmed against live dev-tools POST/PUT captures.
  `RunAsCaller` was previously silently dropped on every POST/PUT
  built from a cmdlet.

- **`SerializeMachineRobotSessions` falls back past `Robot.Username`
  for Modern (folder-user-bound) robots.** The previous implementation
  emitted only `robot?.Username`, which Modern robots leave null
  (carrying the real user name on `Robot.User.UserName` instead). The
  result was that a user-bound trigger round-tripped as `[{}]` in the
  CSV cell, and the next `Update-Orch*Trigger` cleared the binding.
  Fixed by chaining `robot?.Username → robot?.User?.UserName →
  mr.RobotUserName` and emitting the first non-empty value. Shared
  helper, so the fix benefits every cmdlet that touches trigger
  MachineRobots (`Get-OrchTriggerDetail`, `Get-OrchApiTrigger`,
  `New/Update-OrchTrigger`, `New/Update-OrchApiTrigger`).

- **`HttpMethodItems` candidates switched to mixed case** (`Get`,
  `Post`, `Put`, `Delete`, `Patch`) matching the wire format the
  server returns on GET — uppercase candidates would round-trip but
  read back lower-case, confusing dirty-detection on subsequent
  Updates.

- **`OrchAPISession.CreateTestSet` return type:** `void` → `TestSet?`.
  The POST response body was previously captured but discarded; the
  new return matches every other Create method in the file and lets
  `New-OrchTestSet` emit the created entity.

### Fixed

- **`New-OrchApiTrigger` POST 500 from missing structural fields.**
  Wire investigation confirmed the server treats `Tags`,
  `MachineRobots`, and `Slug` as required even though Swagger marks
  them optional. The cmdlet now defaults them when callers omit, so
  barebones invocations succeed.

- **`Get-OrchApiTrigger -ExportCsv` MachineRobots round-trip wipes
  Modern-robot bindings.** Covered by the
  `SerializeMachineRobotSessions` change above.

## [1.5.0] - 2026-05-21

Architecture cleanup release. The cache layer collapses into a single
registry-driven hierarchy on a new cross-family base class. `Clear-OrchCache`
gains folder-level granularity with auth-safe scope dispatch. Every shipped
help md is aligned against swagger v20.0, and 8 previously-undocumented
cmdlets join the help corpus.

### Added

- **`Clear-OrchCache` -- scope-aware `-Path` dispatch.** Path shape now selects
  the clear scope:
  - `Clear-OrchCache .` (most common) — clear only the current folder's cache;
    tenant catalog and other folders stay warm.
  - `Clear-OrchCache Orch1:\Shared` — per-folder clear (named folder).
  - `Clear-OrchCache Orch1:\` — tenant + organization caches (the
    root-visible entities).
  - `Clear-OrchCache Orch1:` — drive-level full clear (preserves
    backward-compat with existing scripts).
  - `Clear-OrchCache -Recurse` / `-Depth` — subfolder fan-out for folder paths.
  Every drive is auth-state-gated: unauthenticated drives are silently
  skipped, so no PKCE flow is provoked just to confirm an empty cache.

- **8 PlatyPS help md files** for previously undocumented cmdlets:
  `Add/Get/Remove-OrchBucketLink`, `Add/Get/Remove-OrchQueueLink`,
  `Remove-OrchAssetLink`, `Get-OrchProductVersion`. Endpoints HTTP-log-verified,
  OAuth scopes swagger-verified.

### Changed

- **Help mds: OAuth scope lines aligned with swagger v20.0.** Swept every
  shipped help md and corrected 52 scope drifts. 8 were real corrections
  (e.g., `OR.Execution` → `OR.Jobs` on Trigger cmdlets, `OR.Execution.Read` →
  `OR.Monitoring.Read` on `Get-OrchJobMedia`); the other 44 added the
  `.Write` / `.Read` alternative to scope lines that previously listed only the
  parent scope. The `Copy-OrchAsset/Calendar/Machine/User/Webhook` mds retain
  their richer `(source) / (destination)` annotation.

- **Help mds: SYNTAX parameter order standardised** — Path/Recurse/Depth
  first, positional next (in position order), named last (alphabetical). New
  `PlatyPS/Reorder-MdSyntaxParameters.ps1` applies the same canonical order to
  the .md sources that the existing `Reorder-SyntaxParameters.ps1` applies to
  the built MAML; both layers now produce the same order.

- **Cache layer refactor (4 phases plus cleanup).** Collapses a long-standing
  duplication shape across the cache classes:
  - `OrchDriveInfoBase` extracted as the common base for `OrchDriveInfo`,
    `OrchDuDriveInfo`, `OrchTmDriveInfo`. Hoists `_allTenantCache`,
    `_allFolderCache`, `_NameColon`, `_NameColonSeparator`, `RootFolder`, the
    `ClearAllCache` iteration, and abstract accessors for `OrchAPISession` /
    `PartitionGlobalId`.
  - Cache class ctors generalised to accept `OrchDriveInfoBase`, so the
    universal templates serve every family.
  - Family-specific cache duplicates deleted (`DuListCachePerTenant`,
    `DuListCachePerOrganization`, `DuKeyedListCachePerOrganization`,
    `TmListCachePerTenant0`, `TmSingleCachePerTenant0` — pure byte-equivalent
    forks of the universal classes).
  - Family-specific cache classes moved to their family folders:
    `TestManagerCmdlet/OrchTmCache.cs`, `PlatformManagementCmdlet/OrchPmCache.cs`,
    mirroring the existing `DocumentUnderstandingCmdlet/OrchDuCache.cs`
    precedent.
  Net code reduction ≈ 400 lines after the new base file. No behavior change
  for consumers.

### Removed

- **`Edit-OrchConfig -EditorType` parameter retired.** The parameter had been
  marked `[Obsolete]` and hidden from completion in favor of the switch-typed
  `-UseDefaultEditor`. Migration:
  - `-EditorType Default` → `-UseDefaultEditor`
  - `-EditorType Notepad` (or any other value) → omit the switch (Notepad-first
    is the default).
  `-UseDefaultEditor` is Windows-only; on Linux/macOS the cmdlet has always
  cd'd to the config directory and printed an edit-then-Import prompt
  (documented in NOTES on the help md).

- **Du*/Tm0 cache class names** (see *Changed* above). These were internal
  classes; no cmdlet output or public surface is affected.

### Internal

- New `OrchDriveInfoBase.IsAuthenticated` probe property — never triggers a
  token request, used by `Clear-OrchCache` to skip unauthenticated drives
  without invoking PKCE.
- `OrchPSDriveInfoBase` renamed to `OrchDriveInfoBase` (consistency with the
  concrete subclasses, which don't carry the "PS" infix) and moved from
  `OrchestratorCmdlet/` to top-level `UiPathOrch/`, alongside the other
  cross-family infrastructure files (`AuthManager.cs`, `OrchAPISession.cs`,
  `OrchCache.cs`, `OrchEntities.cs`, `OrchExtensions.cs`).
- xUnit suite: 320 passing.

## [1.4.3] - 2026-05-20

Patch release. Adds `Resolve-OrchAuthError` for diagnosing failed
PKCE sign-ins, wires PKCE error messages to point at it, fixes a
`Clear-OrchCache` miss for `DuExtractor` data, and finishes the
DU/TM cache migration started in 1.4.2.

### Added

- **`Resolve-OrchAuthError` — local diagnostic for failed PKCE /
  browser sign-ins.** Takes the URL the browser was left on,
  decodes it entirely locally (no network), and returns
  `ErrorCode`, `TraceId`, `ClientId`, `RedirectUri`, `Scopes`,
  and an actionable `RecommendedAction`. Handles both URL shapes
  seen in the wild (login-error with `returnUrl`, and web-error
  with base64 `errorId`). Tailored diagnoses for `#219`,
  `invalid_request` / Invalid redirect_uri, `invalid_scope`; for
  unrecognised codes asks the user to forward the `traceId` to
  UiPath Identity. xUnit fixtures are verbatim customer payloads.

### Fixed

- **`Clear-OrchCache` silently left stale `DuExtractor` data
  behind on DU drives.** `OrchDuDriveInfo.ClearAllCache` was a
  hand-maintained list and `_dicDuExtractors` was missing from it.
  DU caches now register themselves with the drive's registry and
  `ClearAllCache` iterates uniformly — the class of bug is
  structurally impossible. xUnit regression test added.

- **`DuExtractor` `Format.ps1xml` group header rendered as null.**
  The view referenced a `PathProject` field the entity didn't
  have. Switched to `Path`, which the cmdlet now correctly stamps.

### Changed

- **PKCE / sign-in failure messages now point at
  `Resolve-OrchAuthError`.** When the browser is left on an
  Identity error page and the user Ctrl+Cs the cmdlet, the
  terminating error instructs them to copy the URL, run
  `cd $HOME`, then `Resolve-OrchAuthError '<url>'`. The `cd`
  step is needed because PSReadLine tab-completion of the cmdlet
  name on an Orch drive would re-trigger PKCE before Enter. The
  thrown exception type was swapped from `OperationCanceledException`
  to `InvalidOperationException` so the custom message is printed
  verbatim (PS canonicalises OCE messages on cancellation paths).

- **DU cache architecture: 12 raw `_dic*` fields on
  `OrchDuDriveInfo` migrated to 6 typed cache classes.** `DuRoles`
  and `DuUsers` are now **org-scoped** (singleton across drives in
  the same org) with the PM* 1.4.2 path-isolation pattern — cuts
  API calls when multiple DU drives in the same org are used
  together. The other 4 caches remain per-tenant. 6 DU entities
  gain `ShallowClone()` for the emit-path clone.

- **TM `_dicTmProjects` migrated to a new
  `TmListCachePerTenant0<T>`.** Finishes the cache migration
  started in 1.4.2 — no `_dic*` accumulators remain on
  `OrchTmDriveInfo`.

### Internal

- xUnit suite 300 → 320 (+11 `AuthErrorUrlParserTests`,
  +7 `OrchDuDriveInfoCacheRegistrationTests`, +2 others).

## [1.4.2] - 2026-05-19

Patch release. Two pipeline-input bug fixes in helper functions, three
raw `_dic*` caches retired in favor of small focused cache classes,
and the cmdlet-redesign-plan-p3 doc closes out (raw `_dic*`
accumulator pattern eliminated except for `_dicFolders` itself).

### Fixed

- **`Enable-/Disable-OrchPersonalWorkspace` and
  `Enable-/Disable-OrchUserAttended` lost all but the last input
  when piped to.** These functions declared
  `[Parameter(ValueFromPipelineByPropertyName)]` but had no explicit
  `process` block, so `Get-OrchUser | Disable-OrchUserAttended`
  silently disabled only the last user. Direct invocation
  (`-UserName a,b,c`) was unaffected and remains unchanged.

- **`Logging.Enabled` now defaults to `true` when the `Logging`
  section is present but `Enabled` is unspecified.** Previously a
  config with only `Logging.Level` set (and `Enabled` omitted)
  produced no log output at all — the log folder was created (by
  `Get-OrchLogLocation`) but stayed empty, with no signal why. This
  matched the drive-level `Enabled` convention (null → on) nowhere,
  and was a frequent support trap when diagnosing auth issues. An
  explicit `Logging.Enabled: false` is still respected; absent
  `Logging` section still means no logging.

- **Auth-diagnostics / HTTP log was lost when a sign-in hung or
  failed (e.g. PKCE `#219`).** Even with logging correctly enabled,
  `AsyncLogWriter`'s time-based flush was only re-evaluated when the
  *next* entry was dequeued — so a lone buffered entry with no
  follow-up (exactly the pre-auth diagnostics block written just
  before a PKCE listener that then blocks on a browser callback that
  never comes) was never written: the log folder was created but the
  file stayed empty. Together with the `Logging.Enabled` fix above,
  this is the second half of the "log folder exists but is empty when
  diagnosing an auth failure" support trap. The interval flush is now
  a real deadline (capped at the time remaining until the next flush
  is due), so a single buffered entry is persisted within
  `flushIntervalMs` even while the producer is idle or blocked; batch
  flush and graceful-dispose drain are unchanged. Regression tests
  added — the existing `AsyncLogWriter` suite all disposed before
  asserting (dispose drains), so none covered the idle-flush path.
  Note: this restores log *capture* during a failed sign-in; it does
  not change authentication behaviour itself.

- **PM records could carry another drive's per-drive `Path`** — when
  results were retained (a variable, or queried across same-org
  drives) every element showed the *last* drive's `Path`. The 1.4.0
  fix had attached `Path` via a per-`WriteObject` PSObject
  `NoteProperty`, which didn't hold (PowerShell binds PSObject members
  to the shared cached base object). `Path` is a plain DTO property
  again, Shallow-cloned per emit before it's stamped — independent per
  drive, the rest still shared with the singleton, and safe under the
  now-parallel `Get-Pm*`.

- **Cloud sign-in failed with `#219` "user has not accepted the
  invitation" for Entra-ID-federated organizations.** The Cloud
  Identity URL was auto-derived org-scoped
  (`https://cloud.uipath.com/{org}/identity_`); that authorize
  endpoint resolves a federated user into an org membership /
  invitation check that returns errorCode 219. Local UiPath accounts
  were unaffected (which is why it shipped unnoticed). Introduced in
  v0.9.15.5 (commit d57c287, whose comment wrongly assumed "Identity
  now requires /{org}/identity_/"); pinned by a customer release
  bisection (v0.9.15.4 OK → v0.9.15.5 NG). Cloud now auto-derives
  host-level `https://cloud.uipath.com/identity_` (same form as
  Automation Suite), verified end-to-end on current Cloud Identity.
  An explicit `IdentityUrl` still overrides for non-default Identity
  Servers.

### Changed

- **PM audit log cache (`_dicPmAuditLogs`) migrated to
  `IncrementalCachePerTenant`.** Uses the entity as its own key, so
  the previous `HashSet<PmAuditLog>` structural-dedup semantic is
  preserved while the cache joins the standard
  `Get-OrchAuditLog`-style lifecycle (`Fetch` / `GetCache` /
  `ClearCache` / per-tenant exception cache).

- **PM bulk-resolve cache (`_dicPmBulkResolveByName`) migrated to a
  concrete `PmGroupMembersCache`.** Static storage keyed by
  `(partitionGlobalId, kind, name)`, so all drive instances pointing
  at the same org share one cache — bulk resolution (e.g. during
  `Add-OrchFolderUser`) of the same name across multiple drives no
  longer re-pays the API call. Negative caching preserved: the API
  returns `null` for unresolved names and that null is kept so the
  next lookup is a cache hit. The class is concrete (not generic)
  because the chunk size (20), key shape, and value type are all
  fixed by this one endpoint; a generic class would expose unused
  flexibility for no real consumer.

- **Robot log cache (`_dicRobotLogs`) migrated to a concrete
  `RobotLogsCache`.** Per-folder `ConcurrentBag<Log>` accumulator
  (the API returns `Log.Id == 0` so per-id dedup isn't possible),
  `IFolderCacheClearable`-registered, so `Clear-OrchCache -Path
  <folder>` now flushes the right slice without manual null-out.

### Internal

- `Find-OrchFolderNoUserAssigned` now emits a `Write-Verbose` line
  for the folders it silently skips, so `-Verbose` reveals which
  folders failed to resolve.
- ScriptAnalyzer Warnings reduced from 23 → 11 in `Staging/`; the
  remaining 11 are all intentional `Write-Host` in
  `Staging/Examples/*.ps1` sample scripts.
- `design/cmdlet-redesign-plan-p3.md` Group F closes out (0 bespoke
  raw caches remaining outside of `_dicFolders` itself, which
  carries its own multi-phase fetch + lock-and-publish design from
  1.4.1).

## [1.4.1] - 2026-05-15

Patch release. Headline is a thread-safety fix that eliminates
intermittent `Cannot find path '<folder>'` errors under multi-row
`Set-OrchAsset` / `Set-OrchCredentialAsset` / `Set-OrchSecretAsset`
pipelines. Plus deterministic-failure caching and a cache-class
consolidation pass.

### Fixed

- **`Cannot find path '<folder>'` under multi-row `Set-Orch*Asset`
  pipelines.** The folder cache was published incrementally, so a
  parallel worker thread could observe a partial list and miss a
  folder that actually existed. Build and publish are now atomic. The
  same fix protects `Copy-Item`'s mid-copy folder addition.

### Changed

- **`ExceptionCache` now caches deterministic non-HTTP failures.**
  Repeated calls that hit a deterministic gate (e.g., API-version
  checks) no longer re-pay the failure cost. Adds 410 (Gone) and 501
  (Not Implemented) to the HTTP whitelist. `Get-OrchAlert`'s
  API-version guard benefits directly.

- **`CurrentUser` and the four session cmdlets join the standard
  cache hierarchy.** `Get-OrchCurrentUser` now uses
  `SingleCachePerTenant`; `Get-OrchUserSession`,
  `Get-OrchMachineSession`, `Get-OrchUnattendedSession`,
  `Get-OrchAlert` use `IncrementalCachePerTenant` /
  `IncrementalCachePerFolder`. Observable behavior unchanged.

### Internal

- Cmdlet class rename `*Command` → `*Cmdlet` (resolves DTO name
  collisions; cmdlet noun-verb names unchanged).
- `_dic` prefix removed from `OrchDriveInfo` scalar fields that were
  never dictionaries.
- 14 backward-compat shim methods on `OrchDriveInfo` retired; direct
  cache-class access is canonical.
- `ReleaseNotes.md` removed — `CHANGELOG.md` is the single source.
- Per-organization Path isolation Phase 4 cleanup (final loose ends
  on `NuLicensedGroupMember`, `AvailableUserBundles`,
  `UpdateLicensedGroupResponse`).
- Test infrastructure modernized to fixture-based round-trips,
  eliminating tenant-state-dependent assertions.

## [1.4.0] - 2026-05-13

The headline is the **per-organization cache `Path`-isolation refactor**
that was queued by 1.3.0's plan doc and shipped here in three phases.
Org-scoped entities (PM users, groups, robot accounts, external apps,
licenses, allocations, directory search results, etc.) used to carry a
drive-local `Path` field on what was actually a singleton instance
shared across all drives in the same org, which raced under
multi-drive cmdlets. Their `Path` now lands on a `PSObject`
`NoteProperty` per `WriteObject`, so the singleton stays a singleton
and each emitted record carries its own drive context.

Plus: **per-drive auth logging with secret masking** (to support
diagnosing PKCE issues like "user has not accepted the invitation"
errors from the Identity Provider), **PKCE serialization** so
multi-drive auth doesn't crash on a port-8085 listener collision, and
a few smaller table / sort polish items.

### Added

- **Per-drive auth diagnostics + auth HTTP traffic logging** in the
  existing drive log file (`Get-OrchLogLocation`). Triggers once per
  drive per session on first auth flow (PKCE / Confidential App /
  Refresh / Username-Password) or on first API call (PAT mode), so
  support requests can lean on "send me the log file" instead of
  "what's the org URL, what's the IdP, what's the scope, what's the
  app type" round trips. The block includes UiPathOrch / PowerShell
  / .NET / OS versions and the drive's auth-relevant PSDrive settings
  (Root, Edition, IdentityUrl, AppId, RedirectUrl, HttpListener,
  Scope, Username, UseInPrivate, IgnoreSslErrors, ProxyEnabled —
  AppSecret / AccessToken / Password / proxy credentials are
  intentionally excluded). Auth call traffic (`/connect/token`,
  `/api/Account/Authenticate`) is also recorded at the same
  `LoggingLevel` granularity as API calls (Info: summary only;
  Trace/Verbose: with bodies; errors: full), with `access_token`,
  `refresh_token`, `id_token`, `client_secret`, `code`,
  `code_verifier`, `assertion`, `password` redacted to
  `***REDACTED***`.

### Fixed

- **Multi-drive cmdlets no longer crash with "port 8085 in use"
  when more than one drive needs PKCE auth.** PKCE flow's
  `HttpListener` is serialized across drives via a static lock —
  already-authenticated drives still fetch in parallel; only drives
  that need to open the browser queue up behind each other so the
  port handoff is clean.

### Changed

- **Per-organization cache entities no longer carry their
  drive-local `Path` field.** Affected:
  `LicenseInventory`, `AccountLicense`, `PmAuthenticationRoot` (Phase
  1 — `SingleCachePerOrganization`); `PmUser`, `PmGroup`,
  `PmRobotAccount`, `ExternalClient`, `ExternalResource`,
  `AvailableUserBundle`, `TenantAllocation`, `NuLicensedGroup`,
  `NuLicensedUser`, `AccessAllowedMember` and the inherited
  `NuLicensedGroupMember` (Phase 2 —
  `ListCachePerOrganization`); `PmGroupMember`,
  `PmDirectoryEntityInfo` (Phase 3 — sub-entities). Drive context is
  attached as a `PSObject` `NoteProperty` at `WriteObject` time via
  the new `OrchExtensions.WithPath<T>` helper. PowerShell-level
  property access (`$x.Path`) is unchanged from the caller's
  perspective; only the underlying type-system structure moves.

- **Multi-drive output is now sorted by drive name in
  `EnumOrchDrives`** (already true for `EnumPmDrives`). Cmdlets like
  `Get-OrchProductVersion -Path B:,A:` emit in `A:` then `B:` order,
  which makes multi-drive tables read predictably. Fetches still
  run in parallel; only the consumer-side yield order is fixed.

- **`Get-OrchProductVersion` has a typed format view.** Five-column
  table — `Path` / `Version` / `Deployment` / `ConfigsVersion` /
  `Timestamp` — instead of the generic property-list fallback.

### Internal

- `GetPSPath` extension methods for the org-shared entity types now
  take an explicit `drivePath` argument (was: read `entity.Path`).
  Around 50 call sites updated. `DriveScopedCompleter<TEntity>.GetTipHelp`
  also gained an `OrchDriveInfo drive` parameter so PM entity
  completers can supply the path.
- `ListCachePerOrganization.Get` / `Get(id)` run their initializer
  exactly once at publish time (inside the partition lock) rather
  than on every cache hit. The cache-hit re-init was a leftover from
  the `Path`-on-entity model and would race with itself across
  drives in the same org. Detail-lookup path also short-circuits
  when `_getterId` is null.
- `OrchLog`'s `BuildCombinedLogBlock` and `WriteLogBlockAsync` are
  now `internal` so `AuthManager.SendWithLogging` can reuse the same
  block format and writer instead of re-rolling them. A shared
  call-id counter (`OrchAPISession.NextCallId`) means auth calls
  appear in the same chronological log sequence as API calls.
- `design/per-organization-cache-path-isolation.md` updated with
  Phase 1-3 completion notes and a short list of remaining
  cosmetic-alignment work (`UpdateLicensedGroupResponse.Path`,
  `NuLicensedGroupMember.PathGroupName`,
  `AvailableUserBundles.GroupName`/`PathGroupName` — all Response
  wrappers with caller-supplied drive context, not race-prone).

## [1.3.0] - 2026-05-13

Two themes: **Azure AD B2B guest support** across the user/folder-user
cmdlets, and **cache-class hardening** — race conditions and thread-safety
issues uncovered by a methodical review of the cache classes. Plus a new
`Get-OrchProductVersion` cmdlet, an internal `ChainedThreadPool` to bound
the cap on 2-phase fetchers, and near-instant Ctrl+C across more cmdlets.

### Added

- **`Get-OrchProductVersion`** — hits `/api/Status/Version` to surface the
  Orchestrator product version (distinct from the API version surfaced by
  `Get-OrchSetting`). Useful for scripts that need to gate behaviour on
  Orchestrator version rather than API contract.

- **`Get-OrchUserDetail`, `Get-OrchTriggerDetail`, `Get-OrchProcessDetail`** —
  dedicated cmdlets for the per-id detail API calls that were previously
  reachable only through the `-ExpandDetails` switch on `Get-OrchUser`,
  `Get-OrchTrigger`, and `Get-OrchProcess`. The new cmdlets make the
  intent explicit at the call site (the parent `Get-*` cmdlet's
  one-fetch shape stays cheap by default) and the corresponding
  `-ExpandDetails` switches now emit a deprecation warning naming the
  canonical detail cmdlet. The old switches still work for backwards
  compatibility and will be removed in a future major release.

### Fixed

- **Azure AD B2B guest users can now be addressed by their canonical
  EmailAddress.** B2B guests have a mangled tenant-form `UserName`
  (`foo_bar.com#ext#@tenant.onmicrosoft.com`) that differs from their
  EmailAddress (`foo@bar.com`). Previously many cmdlets only matched
  `-UserName` against the mangled tenant form, so a caller who passed the
  EmailAddress they actually remember got "no match" — even though
  `Add-OrchFolderUser` had always accepted EmailAddress via its Identity
  Server lookup, breaking the add/remove symmetry. Now `-UserName`
  matches against UserName OR EmailAddress on:
  `Get-OrchUser`, `Get-OrchUserDetail`, `Remove-OrchUser`,
  `Set-OrchAsset`, `Set-OrchSecretAsset`, `Set-OrchCredentialAsset`,
  `Get-OrchFolderUser`, `Add-OrchRoleToFolderUser`,
  `Remove-OrchRoleFromFolderUser`, `Remove-OrchFolderUser`,
  `Move-OrchFolderUser`, `Copy-OrchFolderUser`, `Remove-OrchRoleFromUser`,
  `Remove-OrchAssetUserValue`. `Copy-Item -Recurse` (folder-user copy
  path) covered too.

- **`Get-OrchQueueItem` no longer fails on strict-OData Orchestrators.**
  Three related issues: the default `-OrderBy DeferDate` was rejected
  ("The property 'DeferDate' cannot be used in the `$orderby`"), filter
  values had unencoded spaces, and a non-`$`-prefixed legacy
  `&orderby=Id desc` was always appended alongside the canonical
  `$orderby`. Default is now `Id`, filter values are percent-encoded,
  and the duplicate clause is dropped.

- **`Remove-OrchAssetUserValue` matches by UserId instead of by
  user-value `UserName`.** UserValue entries store the tenant-form
  UserName for B2B guests, which doesn't match the EmailAddress form a
  caller would naturally type. The cmdlet now resolves the caller's
  `-UserName` patterns to a set of tenant User IDs (matching either
  field) and filters UserValues by the stable UserId. Wildcard
  semantics preserved.

- **`ListCachePerOrganization.Get(id)` cached the detailed-fetch
  exception in the wrong slot.** The `try` block called
  `_exception.CacheException(partitionGlobalId, ex)` (the org-level
  cache) but the matching `ThrowCachedExceptionIfAny` at the top of the
  method read `_exceptionDetailed` (the per-`(org, id)` cache). Cached
  failures were never re-thrown — every retry re-issued the failing API
  call. Now routed to `_exceptionDetailed` with the composite
  `(partitionGlobalId, id)` key.

### Changed

- **Near-instant Ctrl+C across more cmdlets.** `Get-OrchUserDetail`,
  `Get-OrchLibraryVersion`, `Get-OrchTestDataQueueItem`,
  `Get-Orch{Asset,Bucket,Queue}Link`, and `Get-OrchPackageVersion` were
  migrated to a new internal `ChainedThreadPool` plumbing that bounds
  the concurrency cap on 2-phase fetchers (previously each phase opened
  its own `OrchThreadPool` and stacked to cap=4×4=16 against a single
  Orchestrator). The consumer also now bails immediately on Ctrl+C
  instead of waiting for the next iteration boundary.

- **`Tests/SelfContained.Tests.ps1` is tenant-state independent.** The
  suite no longer assumes specific user accounts or folders on the
  tenant, picks an alternate `DirectoryUser` dynamically, and creates
  its own smoke folder. Added the `B2BRegression` Describe (`BF1`-`BF7`)
  covering the EmailAddress-form matching on the FolderUser / User
  cmdlets.

### Internal

- **Cache classes — race-condition fixes.**
  - `IndexedListCachePerFolder`: the inner per-folder dict was plain
    `Dictionary<,>` while the outer was `ConcurrentDictionary`. Cmdlets
    like `Get-OrchTestDataQueueItem` (`ChainedThreadPool` Phase2 over
    queues in one folder) and `Get-OrchProcessRequirement`
    (`OrchThreadPool` over releases in one folder) hit the inner from
    multiple threads sharing the same folderId, risking
    `InvalidOperationException` on rehash and silent stale lookups. Inner
    switched to `ConcurrentDictionary`; first-touch uses `GetOrAdd`.
  - `IncrementalCachePerFolder` / `PerTenant` / `PerProject`: the
    `Fetch` / `AddToCache` "TryGetValue → mergeFunc → indexer-assign"
    sequence was not atomic. Switched all 6 callsites to
    `AddOrUpdate`, so merge + publish can't lose a concurrent writer.
  - Per-Tenant `IndexedCachePerTenant`, `KeyedSingleCachePerTenant`,
    `KeyedListCachePerTenant`, and the three `Tm*` siblings now use
    the same TryGet → lock → TryGet → fetch → publish pattern as
    `SingleCachePerTenant` / `ListCachePerTenant`. Concurrent Get on
    the same key no longer issues duplicate API calls.
    `TmSingleCachePerTenant0` gained its missing `_lock` field.
  - Per-Organization cache classes (`Single`, `List`, `KeyedSingle`,
    `KeyedList`) now serialize fetches per-partition rather than
    per-instance (`Single`/`List`, which allowed duplicate fetches
    across drives in the same org) or per-global (`KeyedSingle`/
    `KeyedList`, which serialized fetches across unrelated orgs).
    A static `ConcurrentDictionary<string, object>` of partition-keyed
    lock objects gives same-org → same-lock → serialized, different-org
    → different-locks → parallel.
  - `IndexedListCachePerFolder.ClearCache(folderId)` /
    `ClearCache(folder, id)` no longer wipe every cached exception in
    the class — they scope the clear to the folder / `(folder, id)`
    actually being invalidated.
- **OrchThreadPool**: dispose race tamed, `Impl` class hidden from
  callers, factory functions no longer marshal through `SyncContext.Post`.
- 5 raw dictionaries on `OrchDriveInfo` migrated to typed cache classes:
  `_dicQueueItems`, `_dicTestCaseExecutions`, `_dicTestSetExecutions`,
  `_dicJobsHavingExecutionMedia` → `IncrementalCachePerFolder`;
  `_dicTestCaseAssertions` → `KeyedListCachePerFolder`.
- `OrchDriveInfo` drops the `GetUsers()` / `GetUser(user)`
  backwards-compat shims; callers now use `drive.Users.Get()` /
  `drive.UsersDetailed.Get(id)` directly.
- README / `psd1` clarify UiPathOrch is open-source and not part of the
  product. (No functional change.)
- `design/per-organization-cache-path-isolation.md` captures the planned
  PSObject-NoteProperty refactor for moving the drive-local `Path` field
  off shared org-scoped entities — deferred to the next release.

## [1.2.2] - 2026-05-10

Patch release: two fixes for `Add-OrchUser` and `Copy-Item`, plus
internal cleanup.

### Fixed

- **`Add-OrchUser` multi-row CSV no longer clobbers earlier-row scalar
  values when a later row's cell is blank.** In the per-(user, role)
  CSV pattern, blank cells on rows 2+ silently cleared values set by
  row 1, dropping the user's `UnattendedRobot` / `ExecutionSettings`
  configuration at POST time.

- **`Copy-Item -Recurse` no longer spams HTTP 500 warnings from
  Test Manager copies on older Orchestrator.** Test Manager API
  endpoints (`/odata/TestSets` etc.) are not serviceable on Orch
  ≤ 23.4 (ApiVersion ≤ 16), and partially broken through Orch 25.10
  (v17). `Copy-Item` now skips those copies on those versions.

### Changed

- **Edition wording aligned with the `OrchEdition` enum.** README,
  release notes, and `Get-PmLicense*` help pages now say "on-premises
  Orchestrator" rather than "Standalone" or "MSI". `"msi"` and
  `"standalone"` aliases in the edition parser are retained for
  backwards compatibility.

- **`AuthManager`'s PKCE listener loop logs caught exceptions** for
  diagnosis (DebugView / VS Output only; Release binaries unchanged).

### Internal

- Link cmdlets consolidated onto three generic base classes; public
  surface preserved.
- `Assign*` / `MergeDescription` helpers cleaned up.
- `AsyncLogTest` console-app project replaced with xunit tests so CI
  exercises `AsyncLogWriter` every build.
- Test coverage expanded: xunit 205 → 292.

## [1.2.1] - 2026-05-08

Patch release: a `Copy-Item` bug that silently shared the source
entity into destination folders on same-drive copies, plus a
follow-up cache-invalidation bug in the link cmdlets that left the
target folder's view stale until the next `Clear-OrchCache`.
`Export-OrchBucketItem -Recurse` also stops duplicating downloads of
linked buckets, and tab completion on the link cmdlets has been
tightened. Most of these surfaced once users started exercising the
asset / queue / bucket link feature shipped in 1.2.0.

### Fixed

- **`Copy-Item` no longer shares the SOURCE entity into destination
  folders on same-drive copies.** When you copied a folder containing
  linked assets / queues / buckets to another folder on the same drive
  (e.g. `Copy-Item Orch1:\TestFixture_Base Orch1:\TestFixture_CopyDest
  -Recurse`), the dst didn't actually get its own copy of those
  entities — it got a pointer to the src. `Get-OrchAsset` against the
  dst returned the same Id as the src, and `Set-OrchAsset` against
  what looked like the dst's asset silently mutated the src's value.
  Only entities that already had at least one link in src were
  affected (unlinked entities were copied cleanly). Cross-drive copies
  between two different drives were unaffected.

  Root cause: the source-to-destination folder mapping inside
  `Copy-Item` matched source folders against the global folder pool by
  full path, so on a same-drive copy the source folders matched only
  themselves — the link-re-establishing step then added the new
  destination folder to the SOURCE entity's share list rather than
  letting `Copy-Item` create a fresh destination entity. The mapping
  now rebases each source link folder relative to the source folder
  being copied and its destination counterpart (handling descendant /
  ancestor / sibling-cousin shapes), so same-drive copies produce
  cleanly-separated destination entities linked together within the
  destination tree only.

- **Stale target-folder cache after `Add-Orch{Asset|Bucket|Queue}Link`
  and `Remove-Orch{Asset|Bucket|Queue}Link`.** After linking an entity
  from `Orch1:\Foo` to `Orch1:\Bar`, queries against `Bar` (e.g.
  `Get-OrchAsset`, `Get-OrchAssetLink`) returned the cached pre-link
  snapshot — the freshly-shared entity was missing from `Bar`'s view
  until the next `Clear-OrchCache`. The cmdlets now precisely
  invalidate the affected entity's link-visibility cache and the link
  target folders' per-folder entity list, instead of either flushing
  every entity's link cache drive-wide or leaving the per-folder list
  cache stale.
### Changed

- **`Export-OrchBucketItem -Recurse` deduplicates linked buckets
  across the walk.** A bucket linked to N folders appears in every
  folder's enumeration with the same Id, so the previous code wrote
  the same items into one folder path per folder it was accessible
  from (e.g. 3 items × 3 folders = 9 file writes for what represents
  3 unique files). The duplicates were technically a faithful mirror
  of the source folder layout, but they wasted disk space and download
  bandwidth, and most users wanted just one copy of each unique file.
  The cmdlet now writes the items under the first folder it sees the
  bucket from and emits a `WriteWarning` for each subsequent
  encounter — the link is surfaced rather than silently dropped, so
  the user can choose to scope their next call (e.g.
  `-Path SomeSpecificFolder`) if they actually wanted the per-folder
  mirror.

- **Tab completion tightened on the link cmdlets.**
  `Get-Orch{Asset|Bucket|Queue}Link` and
  `Remove-Orch{Asset|Bucket|Queue}Link` `-Name` now only suggests
  entity names that actually have a link beyond their home folder
  (the previous behaviour offered every entity in the folder, most of
  which would no-op when the cmdlet ran). `Remove-Orch{...}Link`
  `-Link` now also has a completer that suggests the folders the
  entity is currently linked to, instead of letting PowerShell fall
  back to provider path completion. Both filter against `-Name` /
  `-Link` values already supplied in the same call.

### Internal

- `Copy-Item`'s link-re-establishing step switched from "return after
  the first matching destination folder" to iterating all matches with
  Id-based dedup. Defensive — in normal incremental copies the dedup
  catches the duplicate Ids of shared entities so the end state is
  identical, but the new code is more robust if a single share-API
  call fails partway (the remaining folders still get tried) or if the
  destination happens to contain non-linked duplicates of the same
  name (each Id gets its own attempt instead of silently losing the
  rest).
- **`release.yml` now runs `dotnet format --verify-no-changes` and
  `dotnet test` before `Publish-Module`.** The Release and CI
  workflows previously fired in parallel on a release commit and ran
  on separate runners, so Release usually finished — and shipped to
  PSGallery — before CI reported any failure. The 1.2.0 release
  exposed this when latent format violations on master were caught by
  CI a few seconds after PSGallery had already accepted the publish.
- **3-link test data entities added to `TestData/Fixture`**
  (`asset-shared3` / `bucket-shared3` / `queue-shared3`, each owned
  by Production and linked to Development / QA / SubA), plus a Pester
  `Copy-Item link reproduction` Describe in `CleanTenant.Tests.ps1`
  that copies the test data tree into a sibling root and asserts
  every multi-link entity's link set is reproduced end-to-end.
  Catches the bugs above as Pester regressions.
- Per-entity precision in the link cache invalidation that runs after
  Add/Remove-Link API calls — replaces the previous drive-wide flush
  of every entity's link-visibility cache. Unrelated entities' cached
  data is no longer collateral damage of an unrelated link change.
- Tightened completers share scaffolding through a small generic base
  hierarchy, so the asset / bucket / queue variants are each defined
  in a few lines that just supply the entity-specific API hooks.
- Pre-existing `dotnet format` violations across several source files
  cleaned up, including a control-flow construct where local and CI
  formatters disagreed about indentation.

## [1.2.0] - 2026-05-07

Two themes: **link-management cmdlets for shared assets, buckets, and queues** —
the folder-link feature that the Orchestrator UI surfaces but UiPathOrch had no
way to inspect or manage from PowerShell — and **comprehensive Ctrl+C support**
across the cmdlet surface. Many cmdlets that previously ignored Ctrl+C during
long operations now bail promptly between iterations.

### Added

- **Asset link trio**: `Get-OrchAssetLink`, `Add-OrchAssetLink`,
  `Remove-OrchAssetLink` for managing folder-shared assets. Enumerates assets
  shared across folders, links an asset to additional folders, or unlinks. The
  `AssetLink` entity surfaces `Path / Name / Link / AssetId / FolderId /
  LinkFolderId` for pipeline composition. `Get-OrchAssetLink` streams output in
  folder/asset order with a per-folder lookahead window so consumer drain
  overlaps producer-side API calls.
- **Bucket link trio**: `Get-OrchBucketLink`, `Add-OrchBucketLink`,
  `Remove-OrchBucketLink` mirroring the asset-link cmdlets, with the
  `BucketLink` entity.
- **Queue link trio**: `Get-OrchQueueLink`, `Add-OrchQueueLink`,
  `Remove-OrchQueueLink` mirroring the asset-link cmdlets, with the
  `QueueLink` entity.

### Fixed

- **Ctrl+C now interrupts long-running operations consistently.** Across more
  than 150 sites, cmdlets that iterate over folders, drives, or per-item
  collections now check the cancel token between iterations. Previously many
  cmdlets would only bail at very coarse boundaries — a `Remove-OrchLibrary`
  with hundreds of versions, or an `Update-PmUser` across a dozen drives, would
  run to completion even after Ctrl+C. Affected cmdlets include `Get-OrchJob`,
  `Get-OrchAuditLog`, `Export-OrchJobMedia`, `Remove-OrchLibrary`,
  `Update-OrchProcessVersion`, `Redo-OrchQueueItem`, `Copy-PmGroup`,
  `Copy-PmExternalApplication`, `Set-PmRobotAccount`, `Update-PmUser`,
  `Add-DuUser`, plus many more.
- **Cancellable rate-limit waits.** `Get-OrchJob`, `Redo-OrchQueueItem`, and
  `Get-OrchQueueItem` now use a cancellable wait between paged API calls;
  Ctrl+C no longer has to wait the full 600 ms pacing delay.
- **`Invoke-OrchApi -Headers` content-type routing.** Caller-supplied content
  headers (`Content-Type`, `Content-Disposition`, etc.) used to be silently
  dropped because they were added to `HttpRequestMessage.Headers`, which
  `HttpClient` rejects. They now route to `HttpContent.Headers` and override
  the default `-ContentType` when supplied. **Behaviour change**: explicit
  `-Headers` `Content-Type` now wins over `-ContentType`.
- **`Export-OrchJobMedia` enumeration was walked three times** as a lazy
  enumerable (prefetch / count / download), causing repeated drive/folder
  resolution work. Now materialized with `.ToList()` once.
- **`Get-OrchAssetLink`, `Get-OrchBucketLink`, `Get-OrchQueueLink` Ctrl+C**:
  the consumer drain now bails promptly while in-flight API calls run to
  completion (cache stays atomic per folder).

### Removed

- **Four unregistered experimental cmdlet files** deleted that were left in
  the tree with comments stating they didn't actually work
  (`GetMaintenanceSetting.cs`, `GetPmUserProfile.cs`, `GetDirectoryScope.cs`,
  `UpdatePmUserPreference.cs`). None were in the psd1 export list, none had
  tests, none were referenced from the docs. The corresponding internal
  `OrchAPISession` helpers (`GetPmUserProfile`, `GetPmDirectoryScope`,
  `GetMaintenance`, `PutPmUserPreference`) remain available for future reuse.
- **`Test.cs` (`Get-OrchTest`)** debug-only experimental cmdlet whose
  `EndProcessing` ran a background `Task.Run` to insert `cd orch1:` into the
  PSReadLine buffer two seconds after the cmdlet exited.

### Internal

- New `IEnumerable<T>.WithCancellation(CancellationToken)` and
  `CancellationToken.Sleep(int ms)` extension methods on `OrchCommon.cs`.
  The first replaces the
  `foreach (var x in xs) { token.ThrowIfCancellationRequested(); ... }`
  boilerplate that had accumulated to ~150 sites; the second is a cancellable
  drop-in for `Thread.Sleep` for rate-limit pacing. Net −211 lines of cmdlet
  source.
- `catch (Exception)` blocks that wrapped per-iteration API calls now re-throw
  `OperationCanceledException` first, so cancellation is no longer silently
  turned into a `WriteError` record in cmdlets like `Update-OrchCredentialStore`,
  `Update-OrchWebhook`, `Get-PmLicensedGroup`, and others.

## [1.1.0] - 2026-05-06

The headline change is **multi-tenant Automation Suite support** — earlier
releases mis-classified AS as on-premises, stripped the tenant out of the
URL, and broke every data cmdlet against AS.

### Added

- **`Edition` configuration field** for `UiPathOrchConfig.json`. Accepts
  `Cloud`, `AutomationSuite`, or `OnPremises`. If omitted, the edition is
  inferred from the `Root` URL: hosts containing `uipath.com` → `Cloud`,
  2-segment paths (`/{org}/{tenant}`) → `AutomationSuite`, anything else →
  `OnPremises`. Three-way classification replaces the previous two-way
  Cloud-vs-on-prem split that had no concept of AS.
- **`Edition` property on `Get-OrchPSDrive` output.** Surfaces the resolved
  value (explicit or auto-inferred) so users can verify the classification.
- **AS sample (`Orch7`) in the bundled `UiPathOrchConfig.json` template** for
  multi-tenant `https://YOUR_AS_HOST/YOUR_ORGANIZATION/YOUR_TENANT` URLs.
  The existing `Orch5` sample is now scoped to single-tenant Orchestrator on
  Azure App Service (which has always worked via the on-prem code path).
- **`Update-OrchWebhook`** — partial-update cmdlet for webhooks. Patches any
  combination of `Description`, `Url`, `Secret`, `Enabled`, `AllowInsecureSsl`,
  and `SubscribeToAllEvents` via PATCH `/odata/Webhooks({id})`. Closes the
  post-migration gap where `Copy-OrchWebhook` cannot carry the `Secret` (the
  API never returns it).
- **`Update-OrchBucket`** — in-place update for storage buckets via PUT
  `/odata/Buckets({id})`. Supports `NewName`, `Description`, `StorageProvider`,
  `StorageContainer`, `StorageParameters`, `CredentialStore`, `Password`,
  `Options`, `ExternalName`, `Tags`. Primary use case is re-supplying the
  bucket `Password` (S3 secret access key, Azure storage key, etc.) after
  migration; `Password` is write-only on the server and never returned by GET.
- **`Update-OrchCredentialStore`** — in-place update for credential stores via
  PUT `/odata/CredentialStores({id})`. Supports `NewName`, `HostName`, and
  `AdditionalConfiguration`. The cmdlet fetches detailed store data, strips
  the masked `AdditionalConfiguration` from the deep copy (mirroring the
  `Update-OrchUser` UR_Password pattern) so that PUT only carries a fresh
  value when the user explicitly supplies one.

### Changed

- **`Copy-OrchWebhook` nulls the masked `Secret` on copy** instead of
  forwarding it. Previously the server-masked value would be written to the
  destination as a literal string, silently breaking signature verification.
  A warning now points at `Update-OrchWebhook` for re-supplying the real
  secret. The `Copy-OrchBucket` and `Copy-OrchCredentialStore` warnings were
  also updated to name the corresponding `Update-Orch*` cmdlet, matching the
  `Set-OrchCredentialAsset` / `Set-OrchSecretAsset` warning convention.

### Fixed

- **Multi-tenant Automation Suite routing.** Orchestrator API calls
  (`/odata/...`, `/api/...`) now correctly resolve to
  `https://{host}/{org}/{tenant}/orchestrator_/odata/...` for AS, where
  the gateway requires the `/orchestrator_/` service prefix. Previously
  the calls produced URLs the AS gateway misinterpreted (`tenantName=odata`),
  returning the unregistered-portal HTML page, which then tripped the JSON
  deserializer with `'<' is an invalid start of a value`.
- **`Invoke-OrchApi` default base URL.** Relative paths (default base =
  Orchestrator) now resolve through the edition-aware base, so
  `-ApiPath /odata/Folders` works on AS without spelling out
  `/orchestrator_/odata/Folders`.
- **`Identity` and `Token` endpoint resolution.** AS deployments now correctly
  build `/identity_/connect/token` and `/identity_/connect/authorize` paths
  (matching the Cloud convention) instead of the on-prem `/identity` paths.

### Internal

- New regression test (`BaseUrlRoutingTests.OrchestratorApiPathsMustUseBaseUrlOrchestrator`)
  scans the source for any new code that composes Orchestrator API URLs from
  the raw tenant base instead of the Orchestrator-service base. Future
  contributors get a fast-fail signal if they re-introduce the AS routing bug.
- New regression test (`EmbeddedConfigTemplateTests.EveryLocaleTemplateParsesAndDeserializes`)
  parses every per-locale `UiPathOrchConfig.json` template with the runtime's
  JSON options and deserializes into `UiPathOrchConfig`, catching JSONC syntax
  errors and shape mismatches (e.g. an `Edition` value outside the enum) at
  CI time instead of at first Mount on a user's machine.

## [1.0.1] - 2026-05-05

Compatibility-focused patch. The module now connects to and migrates
data into older Orchestrator builds the previous release silently broke
on. Verified end-to-end (Reset / Import-Fixture / Pester suite / Cloud →
on-prem `Copy-Item -Recurse`) against six servers spanning ApiVersion
11 → 20: OC 20.10.16, 21.10.4, 22.4.4, 22.10.1, 23.4.0, MSI 25.10.2, and
Automation Cloud.

### Fixed

- **Queue API — `RetryAbandonedItems` strict-deserialization regression.**
  WebApi v18.0 added `RetryAbandonedItems` to `QueueDefinitionDto`.
  Sending the field to a pre-v18 server (incl. MSI 25.10 reporting
  ApiVersion 17) caused the body to fail strict deserialization with
  `"command must not be null"` / `"queueDef must not be null"` (HTTP
  400). `New-OrchQueue`, `Set-OrchQueue`, and `Copy-Item` for queues
  now strip the field on `ApiVersion < 18`.
- **Release / ProcessSchedule / Asset DTO field gating.** The same
  strict-deserialization pattern broke `New-OrchProcess`, `Set-OrchProcess`,
  `New-OrchTrigger`, `Set-OrchTrigger`, `Set-OrchAsset`, and the
  matching `Copy-Item` paths on older servers. Per-field thresholds
  added based on each server's `$metadata`:
  - `ReleaseDto`: `EnvironmentVariables` / `MinRequiredRobotVersion` /
    `FolderKey` (< 19); `HiddenForAttendedUser` / `EntryPointPath` (< 17);
    `RemoteControlAccess` / `VideoRecordingSettings` /
    `AutomationHubIdeaUrl` / `RobotSize` (< 16). `Patch` and `Put` now
    share a strip helper with `Post`.
  - `ProcessScheduleDto`: `EntryPointPath` (< 19);
    `ActivateOnJobComplete` / `ConsecutiveJobFailuresThreshold` /
    `JobFailuresGracePeriodInHours` / `CalendarKey` (< 17);
    `AlertPendingExpression` / `AlertRunningExpression` / `RunAsMe` /
    `IsConnected` (< 16).
  - `AssetDto`: `AllowDirectApiAccess` and `SecretValue` (< 20). The
    former carries through `Copy-Item` from Cloud and was the headline
    blocker for Cloud → MSI 23.4 / 25.10 asset migration.
- **`New-OrchProcess` returned `Not Found` on ApiVersion < 12.** The
  `GetPackageEntryPoints` action endpoint is v15+ and 404s on older
  OCs (e.g. OC 20.10). The cmdlet now skips the EntryPoint →
  EntryPointId resolution on `ApiVersion < 12`, and the API helper
  returns an empty enumerable for the same threshold — mirroring the
  existing `GetPackageMainEntryPoint < 12` guard.
- **`New-OrchMachine` 404 from an unnecessary lookup on older OCs.**
  CSV-piped rows surface absent values as `[""]`; the cmdlet was
  hitting `/odata/Robots/.../FindAllAcrossFolders` for nothing, and
  the endpoint 404s on older OCs. Empty / whitespace `RobotUsers`
  values are now normalised to `null` so the call is skipped.

### Added

- New self-contained test infrastructure under `Tests/`:
  - `Reset-Tenant.ps1` — wipes deletable entities preserving the current
    user. Deletes queues before processes so SLA-linked queues don't
    block process removal.
  - `Import-Fixture.ps1` — loads the curated `TestData/Fixture/`
    (CSVs, bucket items, packaged nupkg) into a clean tenant. Remaps
    the source drive prefix and clears the cache after package upload.
  - `CleanTenant.Tests.ps1` — Pester 5 suite (29 cases incl. read,
    update, CSV round-trip, the `Export-OrchBucketItem -Recurse` repro,
    and a Classic-folder smoke test). ~15 s end-to-end once the
    fixture is loaded.
  - Target drive comes from `$env:UIPATHORCH_TEST_DRIVE` (default `local`).

### Documentation

- Just-the-Docs site scaffolded under `docs/`. The cmdlet reference and
  how-to pages drop drifty cmdlet counts and wire `Get-Help -Online`
  through to the new Pages site (`docs/help/<locale>/<cmdlet>.md`).
- PS1 functions (`Functions/*.ps1`) reference the MAML help XML via
  `.EXTERNALHELP` so `Get-Help` returns full content for them too.

### Notes

22.10.1 users lose the ability to **set** the v16-era ProcessSchedule
fields (`RunAsMe` / `IsConnected` / `AlertPendingExpression` /
`AlertRunningExpression`) and `Release.RobotSize` via UiPathOrch. Both
22.4.4 and 22.10.1 report `ApiVersion = 15` but expose different field
sets, and the module cannot distinguish them without per-call metadata
probing. Reading the existing values still works.

## [1.0.0] - 2026-05-03

This release marks API maturity. Going forward, breaking changes
will be major-version bumps per SemVer.

### Added

- **`Invoke-OrchApi`** — diagnostic / raw API cmdlet that uses the
  drive's authenticated session, folder context (`X-UIPATH-OrganizationUnitId`),
  and ApiVersion. Parameter set is a superset of Invoke-RestMethod's
  diagnostic-relevant options (`-Method`, `-Body`, `-Headers`,
  `-OutFile`, `-InFile`, `-StatusCodeVariable`, `-ResponseHeadersVariable`,
  `-SkipHttpErrorCheck`); auth / proxy / cert parameters are dropped
  because the drive owns them. Adds `-Identity` / `-Portal` for the
  alternate base URLs and `-Raw` to keep the OData envelope. JSON
  responses become PSObject; OData `value` arrays are unwrapped and
  each item gets a `Path` property. The default Format view groups
  by Path (PSTypeName `UiPathOrch.ApiResponseItem`). Non-GET methods
  call `ShouldProcess` so `-WhatIf` / `-Confirm` apply. The bearer
  token never leaves the module.
- xUnit coverage for `OrchExtensions` wildcard / value-set helpers.

### Changed

- `Get-OrchPSDrive`: `Claims`, `CurrentUser`, `TenantId`, and
  `TenantKey` are now populated immediately for both Confidential
  and Non-Confidential apps. `CurrentUser` derives from the JWT
  `preferred_username` claim with fallbacks for older Identity
  Server deployments.
- Mount success page shows the authenticated user's name and
  refreshed visual design. Footer replaces "You can close this
  window now." with three GitHub links (Need help? · Report a bug ·
  Ask a question, pointing to README / Issues / Discussions),
  translated for de/fr/ja/ko/ro/tr. Long tenant URLs stay on a
  single line and the card grows horizontally to accommodate them
  (previously `word-break: break-all` broke URLs mid-string).
- `Set-OrchAsset`: "ValueType assumed as Text" is now emitted via
  `WriteWarning` rather than `WriteError`.
- **Authorization header is redacted to `***` in HTTP log files**
  (Trace / Verbose levels). Verbose logs are now safe to attach
  to GitHub issues without leaking active tokens.
- The first-connect logging warning is trimmed from a 9-cmdlet
  paragraph to a single line; the full credential-cmdlet list lives
  in `Docs/05-Troubleshooting.md`.
- `Docs/05-Troubleshooting.md` rewritten to lead with `Invoke-OrchApi`
  recipes; raw-token extraction demoted to a Last Resort section.
- README: status badges added; new "Headless / CI" section covering
  `UIPATHORCH_SUPPRESS_CONFIG_CREATION`, confidential-app guidance,
  and `Invoke-OrchApi` for ad-hoc CI calls without token leakage.
- AI-agent docs (`01-Essentials.md`, `04-MigrationGuide.md`,
  `06-ContributingGuide.md`): removed the "use `Start-Transcript`
  to capture `-Verbose` / `-WhatIf` output" sections. Recent
  PowerShell.MCP versions surface every PowerShell stream
  (Verbose, Debug, Warning, Information, ShouldProcess) directly,
  so the workaround is no longer needed.

### Added warnings

- TLS validation disabled: emit once per session when a drive has
  `IgnoreSslErrors = true` so users are reminded that MITM goes
  undetected on that connection.
- Logging on: emit once per session when `Logging.Enabled = true`
  so users know HTTP bodies hit disk.

### Fixed

- `ProgressReporter.WriteProgress` no longer throws
  `DivideByZeroException` when `totalNum` is 0.
- Token-endpoint failures no longer dump the raw response body
  into the exception message; only the OAuth2 error envelope is
  surfaced.
- `RenewAccessToken`'s catch block no longer pollutes pipeline
  output.

#### Critical bugs surfaced by 2026-05 review

- **`Set-OrchAsset` / `Set-OrchCredentialAsset` / `Set-OrchSecretAsset`
  silent corruption with unassigned -UserName / -MachineName.** When a
  user or machine that existed in the tenant but was NOT assigned to
  the target folder was passed via `-UserName` / `-MachineName`, the
  client built a per-Robot UserValue and PUT it; the server returned
  200 OK but **silently dropped the UserValue and wiped the asset's
  Global Value** (`Value=""`, `ValueScope="PerRobot"`,
  `HasDefaultValue=false`, `UserValues=[]`). The asset was effectively
  erased while the cmdlet appeared to succeed. The candidate set is
  now intersected with `FolderUsersWithInherited.Get(folder)` /
  `FolderMachinesAssigned.Get(folder)` so the call is rejected up
  front with the existing "is not assigned to the folder" error.
  Migration: add the user / machine to the target folder first via
  `Add-OrchFolderUser` / `Add-OrchFolderMachine`. Verified against a
  live tenant; covered by new regression tests R9 / R13 / R14.
- **`Copy-Item` / `Copy-OrchAsset` could carry per-User UserValues
  to a destination folder where the user has no access**, triggering
  the same silent-corruption family as above.
  `CopyItem.FindDstUser` resolved candidates via `dstDrive.GetUsers()`
  tenant-wide without verifying folder access; `FindDstMachine` already
  did the right thing via `FolderMachinesAssigned`. `FindDstUser` now
  also intersects with `FolderUsersWithInherited.Get(dstFolder)`,
  emits a `WriteWarning`, and returns `null` so the caller drops just
  that UserValue (not the whole asset). Inheritance is honored — a
  user added at a parent folder remains a legitimate per-Robot target
  in the child. Covered by new regression test R15.
- `Update-OrchTrigger`, `New-OrchTrigger`, and the
  `OrchAPISession.PutProcessSchedule` fallback built
  `StartProcessCronDetails` as `"{advancedCron":"…"}` (leading `"`
  then `{`) which fails JSON parse — the server rejected the PUT
  with 400. Now uses `JsonSerializer.Serialize` for the cron value
  and proper braces.
- `Open-OrchJob`: `-Id` lacked `Mandatory=true`, so omitting it
  bypassed the parameter binder and crashed in `foreach (var id in Id!)`.
  Now rejected at bind time; the catch path also `continue`s
  rather than falling through to `job!.Key`.
- `Get-DuExtractor`: the `-Name` tab completer copy-pasted from
  `Get-DuClassifier` and called `GetDuDocumentTypes` instead of
  `GetDuExtractors`, returning the wrong list.
- `Get-OrchAuditLog`: `-UserName` resolution was wrapped in
  `try { ... } catch { }`; on resolution failure or zero matches
  no UserName filter was added to the OData query, **silently
  widening results to all users**. The catch is removed and a
  `(UserId eq -1)` sentinel narrows to nothing instead.
- `Copy-Item` action-catalog progress was reported on the
  wrong `ProgressReporter` instance due to a stale variable name
  copy-pasted from the prior block.
- `Import-OrchQueueItem` (`BulkAddQueueItem` payload) and the
  TestDataQueue payload concatenated queue names raw into JSON; a
  name containing `"` or `\` broke the JSON. Now escaped via
  `JsonSerializer.Serialize`.
- `OrchAPISession.GetSessionStats` URL ended with a stray single
  quote (`/api/Stats/GetSessionsStats'`) causing 404.

#### Other fixes

- `Start-OrchJob -RuntimeType` invalid no longer `throw`s; emits
  an `ErrorRecord` (InvalidArgument category) so `-WhatIf` /
  `-Confirm` / `-ErrorAction` apply.
- `Add-OrchCalendarDate -ExcludedDate` no longer drops today (UTC)
  on time zones ahead of UTC. The "drop past dates" filter compared
  UTC-stamped values against `DateTime.Today` (local); now compares
  against `DateTime.UtcNow.Date`.
- `Add-OrchFolderUser`: `First()` on an empty bulk-resolve result
  no longer throws `InvalidOperationException`; switched to
  `FirstOrDefault` and the per-row failure now surfaces a warning
  identifying which user couldn't be resolved.

### Changed

- **`Set-OrchAsset` per-row Description handling now merges across
  pipelined input rows** with priority `non-empty > "" > null`
  (last-writer-wins among non-empty). Practical effect:
  `Set-OrchAsset -Description ""` with no other rows clears the
  existing description (previously: preserved); CSV roundtrip is
  lossless because empty cells lose to the non-empty Description on
  the first row. The same merge rule applies to
  `Set-OrchCredentialAsset` and `Set-OrchSecretAsset`.
- `Invoke-OrchApi` caps the response-body read at 8 KB on HTTP
  errors. Previously the entire body was read just to surface a
  1024-character snippet — the user-facing error message is
  unchanged, but multi-MB HTML error pages no longer waste memory.
- **`Copy-OrchAsset` / `Copy-Item` no longer abort the batch
  when destination resources are missing.** When a referenced
  user, machine, queue, calendar, process, bucket, etc. is not
  present (or not assigned to the destination folder) in the
  target tenant, the cmdlet now emits a Warning and skips just
  the affected piece — one per-User value, one referenced
  calendar, or one whole asset — then continues with the
  remainder. Cross-tenant / cross-folder copies run under
  `$ErrorActionPreference='Stop'` complete the rest of the batch
  instead of stopping at the first gap. Unexpected internal
  errors still surface as `WriteError`.

### Internal

- **2026-05 review pass**: surfaced the Critical bugs above plus
  ~30 smaller items. Most have no Release-build effect (empty-catch
  diagnostic logging via `[Conditional("DEBUG")]`,
  `string.Compare(..., true)` → `StringComparison.OrdinalIgnoreCase`
  semantic-equivalent rewrite for ASCII identifiers, dead-code and
  commented-block removals, typo fixes). HTTP layer hardening:
  `OrchAPISession.HttpClient_Send` builds the response log block
  synchronously to avoid racing with the caller's `using` disposal
  of `HttpResponseMessage`; `AuthManager` wraps response messages
  in `using` and drops the unused `RequestRefreshToken`;
  `AsyncLogWriter` shutdown coordinates the synchronous wait with
  `DisposeAsync`'s CancelAfter window. Shared
  `OrchCsvHelper.CsvLine.Split` (RFC 4180) replaces the per-call
  `Split(',') + Trim('"')` in `LoadUserMappingCsv` and
  `TestUserMappingCsv` so quoted fields with embedded commas no
  longer split mid-field. Added `Tests\SelfContained.Tests.ps1`
  `Describe 'Regression-2026-05'` block (R1..R14) and
  `Tests\UnitTests\CsvLineTests.cs` (16 cases).
- Removed 1595 lines of dead multithreaded variants and orphan
  stubs.
- Removed 792 lines of `#if false` / commented-out alternative
  blocks.
- Extracted `RemoveDriveEntityCmdletBase<T>` /
  `RemoveFolderEntityCmdletBase<T>` for tenant- and folder-scoped
  `Remove-*` cmdlets.
- Extracted `DriveScopedCompleter<T>` and `TmProjectScopedCompleter<T>`
  base classes.
- Symmetric self / other base class for tenant-user completers.
- Added `ResolveDepth` / `ResolveSwitchParameter` helpers and
  migrated completer call sites.
- Replaced the `knownSwitchParameters` whitelist with reflection-
  based switch-parameter detection.
- Consolidated duplicate `StaticCandidate` classes.
- Shared `JobIdCompleter` between `Get-OrchJob` and `Open-OrchJob`.
- `OrchCache`: `volatile` + publish-after-init for race-free reads
  on weak memory models.
- Renamed `MyRegex` → `CommaSeparatedTokenRegex`.

### Build / Release

- `Build-Deploy.ps1` now tracked in repo.
- psd1 hygiene: declare `CompatiblePSEditions`, empty
  `VariablesToExport`.
- Release workflow's Assemble step mirrors `Build-Help.ps1` Step 4
  so MAML help is consistent between local and CI builds.
- `Staging/Examples/` is now packaged with the module (release
  workflow previously omitted the folder). The 11 retained scripts
  were also reviewed and refreshed: cmdlet renames from the `OrchPm*`
  → `Pm*` migration applied to `Remove-TenantUsersFromCsv.ps1`;
  `Send-PendingJobAlerts.ps1` and `Send-SuspendedJobAlerts.ps1` no
  longer track in-script state (so they survive a restart and
  cannot fall into a "miss the first mail, miss it forever" hole);
  `StartJob-WhenJobFailed.ps1` passes a real `[DateTime]` to
  `-CreationTimeAfter`. The broken `Add-TenantUser.ps1` (column
  schema mismatch + dead `Add-OrchPmMemberToPmGroup`) was removed
  rather than rewritten.

## [0.9.18.0] - 2026-04-28
### Added
- Webhooks: `Get-OrchWebhookEventType` (lists tenant event types) and `Test-OrchWebhook` (sends a Ping by name).
- Jobs: `Restart-OrchJob` (Faulted-only) and `Resume-OrchJob` (Suspended-only). Tab completion lists only the actionable jobs.
- Triggers: `Test-OrchTrigger` runs the server-side `ValidateProcessSchedule` pre-flight check and returns `IsValid` + `Errors` per trigger.
- Sessions: `Clear-OrchInactiveSession` bulk-deletes Disconnected / Unresponsive unattended sessions tenant-wide.
- Tasks (action center): `Get-OrchTask`, `Get-OrchTaskAcrossFolder`, `Set-OrchTask`, and `Remove-OrchTask`. `Get-OrchTaskAcrossFolder` resolves each task's actual folder PSPath so the pipeline routes correctly into per-folder cmdlets.

### Changed
- Parallelized `Get-OrchTaskAcrossFolder`, `Get-OrchUserSession`, and `Get-OrchRole` across drives/folders.
- Job tab completion: `Restart-OrchJob` / `Resume-OrchJob` / `Stop-OrchJob` now have separate state-scoped caches (Faulted / Suspended / Stoppable) so they no longer compete on a shared filter. Job tooltip leads with `Id`, then DateTimes, State, and the folder + process name (e.g. `Orch1:\Shared\InvoiceProcess`) so `-Recurse` Tab disambiguates folder.
- `dir -Recurse`: each Directory section stays contiguous (parent-grouped). Personal-workspace-first ordering at the drive root is preserved.

### Fixed
- HTTP response and HTTP client handles are now released properly. Long-running sessions no longer leak connection-pool resources.
- Fixed two concurrency races in tab-completion / cache code that could lose entries or corrupt internal state under parallel use.
- `Import-OrchLibrary` / `Import-OrchPackage`: empty or malformed server responses now return null instead of throwing a NullReferenceException.
- Removed two unreachable Format views.

## [0.9.17.0] - 2026-04-25
### Added
- Secret-typed assets (Orchestrator v20+): added `Set-OrchSecretAsset`, `Get-OrchSecretAsset`, and a type-agnostic `Remove-OrchAssetUserValue`. `Set-OrchSecretAsset` treats an empty `-SecretValue` as a silent no-op so CSV round-trip is safe (the API masks `SecretValue` on GET). Removing a per-robot entry on a Secret uses `Remove-OrchAssetUserValue` (the empty-delete convention from Text/Bool/Integer does not apply to Secret).

- `Get-OrchCredentialAsset`: new cmdlet returning only Credential-type assets, with its own `-ExportCsv`. The existing `Get-OrchAsset -ExportCredentialCsv` is unchanged.

- `Format-OrchQueueItem`: new pipeline formatter that groups queue items by `QueueDefinitionId` and emits one `Format-Table` per queue, flattening each item's `SpecificContent` keys into columns. Needed because `Format-Table` locks columns on the first object, silently hiding keys unique to later queues. Paired with a new `Expanded` ScriptProperty (ETS) on `QueueItem` — `Get-OrchQueueItem Q | ForEach-Object Expanded | Format-Table` is the single-queue shortcut.

- `Format-OrchTestDataQueueItem`: new pipeline formatter for test data queues, parsing `ContentJson` and promoting its top-level properties to columns. Groups by queue path; malformed JSON falls back to a raw column rather than aborting.

### Changed
- `Set-OrchAsset`: `-ValueType Credential` and `-ValueType Secret` are now silently skipped (previously `Credential` was skipped but `Secret` would error). Use the type-specific `Set-OrchCredentialAsset` / `Set-OrchSecretAsset`.

- `Get-OrchAsset -ExportCsv`: excludes `Credential` and `Secret` assets (same policy as before, extended to Secret).

- `Copy-OrchAsset`: now supports all five asset types. Secret was previously rejected by the server with "asset secret value cannot be null"; the copy now inserts a `!!!PLEASE UPDATE!!!` placeholder and emits a warning (same pattern as Credential). When the source asset has an `ExternalName` (vault reference), the placeholder is skipped so the vault link is preserved verbatim. This applies to both Global and per-robot UserValue paths.

- `Get-OrchQueueItem`: the 600ms inter-page rate-limit wait is now cancellable (`Ctrl+C` no longer blocks up to 600ms per iteration) and is skipped on the final page (a partial short page means no further API call is coming). Removed 60 lines of commented-out multi-threaded implementation and an unused `WriteQueryUnavailableWarning` method.

- `Get-OrchQueueItem` help: added examples and notes for the `Expanded` ScriptProperty and `Format-OrchQueueItem`.

### Fixed
- v20+ asset retrieval: `/odata/Assets` silently drops Secret-typed assets, while `/odata/Assets/.../GetFiltered` returns `CredentialUsername` as empty for Credential assets. Neither endpoint alone is sufficient. `GetAssets` now merges non-Secret from `/odata/Assets` with Secret-only from `GetFiltered?$filter=ValueType eq 'Secret'` on v20+ servers.

- `Get-OrchSecretAsset -ExpandUserValues`: the Global row was being filtered by `!string.IsNullOrEmpty(asset.Value)` but Secret's `Value` is always null (server masks it), so Global-scope Secret assets were never emitted in the expanded view. Switched the check to `HasDefaultValue`.

- `Copy-OrchAsset` UserValue Credential: the "Please update credential asset passwords" warning only fired for Global-level Credential copies. PerRobot-only Credential copies silently left `!!!PLEASE UPDATE!!!` without any indication. Now warns consistently for both scopes.

- `Copy-OrchAsset` UserValue machine-not-assigned: replaced the duplicate warning + error pair with a single warning (matching other `FindDstMachine` call sites).

### Removed
- Retired `Get-OrchTestDataQueueItemTable`. Use `Get-OrchTestDataQueueItem | Format-OrchTestDataQueueItem` instead. The old function misused the `Get-` verb (emitted format records, not data). Assumed unused; no aliases provided.

## [0.9.16.6] - 2026-04-24
### Fixed
- Install-Module of 0.9.16.5 failed with "authenticode signature of the file 'UiPathOrch.psd1' is not valid" on any machine where the self-signed code-signing certificate was not pre-trusted. Root cause: 0.9.16.5 signed `UiPathOrch.psd1` / `.psm1` / `.ps1xml` / `Functions/*.ps1` in addition to the DLL, and Install-Module verifies Authenticode signatures on script files. Fixed by narrowing the signing scope to `UiPathOrch.dll` only; script files are published unsigned. No functional change.

## [0.9.16.5] - 2026-04-23
### Fixed
- Get-PmLicenseInventory: JSON deserialization failed on tenants with consumable SKUs that report fractional allocation (e.g. AIU `allocated: 1451.8`). Widened `ProductAllocation.total` / `.allocated` from `int?` to `double?`.

### Changed
- Get-PmLicenseInventory / Get-PmLicenseContract: the list-view hint for nested collections no longer suggests `| Format-Table` — e.g. `ProductAllocations : 51 item(s) — use $_.productAllocations` and `Products : N item(s) — use $_.products`.

## [0.9.16.4] - 2026-04-22
### Added
- Get-PmLicenseAllocation: New cmdlet that returns per-tenant robot / runtime license allocations for a UiPath Automation Cloud organization (Robots & Services tab of Admin / Licenses). Parameters: -Tenant (wildcards, tab completion), -Path. Organization-scoped; Automation Cloud only.

- Get-PmLicenseInventory: New cmdlet that returns the organization-level license inventory dashboard, bundling five collections into one object: productAllocations, userLicensingBundles, entitlementUsages, availableServices, mlKeys. Parameters: -Path. Organization-scoped; Automation Cloud only.

- Get-PmLicenseContract: New cmdlet that returns the full license contract for an organization including purchased products, bundle templates, entitlements, ML service keys, and the embedded license payload (preserved verbatim). Parameters: -Path. Organization-scoped; Automation Cloud only.

### Changed
- Added Get-Help documentation for Get-PmLicense and the three new Pm license cmdlets.

## [0.9.16.3] - 2026-04-21
### Added
- Get-PmLicense: New cmdlet that returns tenant-level license inventory (allocated / inUse / total per UserBundle). Parameters: -License / -Code (wildcards, tab completion), -Path, -HasCapacity (allocated < total). Includes a formatted view with a usage bar.

### Changed
- Rewrote about_UiPathOrch help topic to reflect the current feature set.

- Added -UseDefaultEditor switch to Edit-OrchConfig.

### Fixed
- Suppress spurious PipelineStoppedException in WriteError when using Select-Object -First.

- Fixed Import-OrchQueueItem double-serialization bug.

- NavigationCmdletProvider review fixes: GetChildNames now writes the correct name / full-path / isContainer values, GetChildItems / GetChildNames honor Stopping mid-loop, GetItem has null guards, empty RenameItem / RemoveItem overrides were removed so the base class throws PSNotSupportedException, and several cmdlets gained [OutputType(typeof(void))].

### Internal
- Pinned .NET SDK to 8 via global.json.

## [0.9.16.2] - 2026-03-20
### Added
- Get-OrchPSDrive: IdentityUrl is now automatically derived from Root when not explicitly configured, so it is always available in Get-OrchPSDrive output. Previously it was null unless specified in the settings file.

- Get-OrchPSDrive: Added Claims property containing decoded JWT access token claims as a PSObject. Access individual claims via `$drive.Claims.prt_id`, `$drive.Claims.email`, etc. Timestamp claims (exp, iat, nbf, auth_time) are converted to local DateTime.

### Changed
- Refactored Update-OrchMachine to use HTTP PATCH with minimal payloads instead of DeepCopy + PUT. Only specified parameters are sent. Machine slots (UnattendedSlots, NonProductionSlots, TestAutomationSlots) can now be set to 0.

- Refactored Update-OrchUser to use per-property dirty flags instead of IEquatable comparison.

- Refactored Set-OrchAsset and Set-OrchCredentialAsset: extracted helper methods, replaced manual DeepCopy with shared utility, and improved PerRobot value lookup performance with Dictionary-based indexing.

- Removed IEquatable implementations from 14 entity types, no longer needed after the Update cmdlet refactoring.

- Major internal refactoring of the tab completion engine and parallel execution infrastructure.

### Fixed
- Fixed Set-OrchAsset Integer parse error message incorrectly saying "bool" instead of "integer".

- Fixed Set-OrchCredentialAsset: empty CredentialPassword no longer silently deletes the Global credential value. Previously, re-importing a CSV exported by Get-OrchAsset -ExportCredentialCsv (which contains empty password fields) could destroy existing credentials. Use Remove-OrchAsset to delete credential assets instead.

### Breaking Changes
- Set-OrchCredentialAsset: `-CredentialPassword ''` no longer deletes the Global credential value. This prevents accidental credential loss when re-importing exported CSVs. PerRobot entry deletion via `-UserName <user> -CredentialPassword ''` is unchanged.

- Update-OrchMachine: Machine slot parameters (UnattendedSlots, NonProductionSlots, TestAutomationSlots) now accept 0 as a valid value. Previously, 0 was treated as "not specified".

## [0.9.16.1] - 2026-03-18
### Added
- Added Set-OrchSetting cmdlet for updating tenant settings, with a Value completer that shows the current value.

- Added Getting Started guide (Docs/00-GettingStarted.md).

- Added CSV Export & Import guide (Docs/03-CsvExportImport.md).

- Added Pester integration tests (119 tests) covering Machine/Queue/Bucket/Asset CRUD, CSV export/import, cross-tenant copy, folder provider operations, error handling, wildcard support, and large-scale PerRobot asset operations.

### Changed
- Entra ID warning now only fires when the tenant has Entra ID integration and the user is not signed in via Entra ID. Previously it triggered for all non-Entra ID users regardless of tenant configuration.

- Improved cross-version migration compatibility: copy and create operations for processes, machines, webhooks, queues, assets, buckets, schedules, and roles now work with older API versions (including On-prem 20.10 / API v11).

- Improved Update cmdlets: Update-OrchQueue, Update-OrchTrigger, and Update-OrchProcessVersion now detect changes before making API calls, skipping no-op updates.

- Refactored Update-OrchMachine to use HTTP PATCH with minimal payloads instead of DeepCopy + PUT. Only specified parameters are sent. Machine slots (UnattendedSlots, NonProductionSlots, TestAutomationSlots) can now be set to 0.

- Refactored Update-OrchUser to use per-property dirty flags instead of IEquatable comparison.

- Refactored Set-OrchAsset and Set-OrchCredentialAsset: extracted helper methods, replaced manual DeepCopy with shared utility, and improved PerRobot value lookup performance with Dictionary-based indexing.

- Replaced undocumented EditRelease API with public PATCH and PutReleaseRetention endpoints.

- Sort target processes by name in Update-OrchProcess.

- Improved organization ID resolution by extracting it directly from the JWT token, avoiding extra API calls.

- Removed unused IEquatable implementations from 14 entity types.

### Fixed
- Fixed Entra ID warning appearing during tab completion by deferring display to cmdlet execution.

- Fixed Set-OrchAsset Integer parse error message incorrectly saying "bool" instead of "integer".

- Fixed Set-OrchCredentialAsset: empty CredentialPassword no longer silently deletes the Global credential value. Previously, re-importing a CSV exported by Get-OrchAsset -ExportCredentialCsv (which contains empty password fields) could destroy existing credentials. Use Remove-OrchAsset to delete credential assets instead.

- Fixed cache and retention comparison issues in Update cmdlets.

- Fixed Queue ReleaseId and Webhook Name for cross-version copy.

- Fixed role cache not clearing on error in CopyRoles, causing stale data.

- Fixed HTTP response body stream race between caller and async logger.

- Fixed minor resource disposal and thread pool issues.

### Breaking Changes
- Set-OrchCredentialAsset: `-CredentialPassword ''` no longer deletes the Global credential value. This prevents accidental credential loss when re-importing exported CSVs. PerRobot entry deletion via `-UserName <user> -CredentialPassword ''` is unchanged.

- Update-OrchMachine: Machine slot parameters (UnattendedSlots, NonProductionSlots, TestAutomationSlots) now accept 0 as a valid value. Previously, 0 was treated as "not specified".

### Docs
- Reorganized documentation: renamed MigrationGuide to 04-MigrationGuide.md, added cross-version migration guidance, library feed settings, Queue SLA auto-assignment, and user investigation procedure.

## [0.9.16.0] - 2026-03-08
### Added
- Added Import-OrchConfig cmdlet. Imports the configuration file and creates PSDrives for all enabled tenants. Use this to apply configuration changes without restarting the PowerShell session.

- Added New-OrchPSDrive cmdlet. Creates a new PSDrive in the current session without using the configuration file.

- Added Get-OrchConfigPath cmdlet. Returns the path to the UiPathOrch configuration file, allowing AI and scripts to directly read or edit it.

- Added Switch-OrchCurrentUser cmdlet. Opens an InPrivate browser window to re-authenticate with a different account. Useful when SSO auto-login prevents account switching.

- Added Entra ID login warning. When connecting to a drive, UiPathOrch checks the JWT token and displays a warning if the user is not signed in via Entra ID. For AD-integrated organizations, UiPathOrch automatically directs the user to the Entra ID login page during PKCE authentication.

- Added handling for deprecated Alerts API: returns an error on API v18+.

- (Experimental) Added New-OrchUserMappingCsv and Test-OrchUserMappingCsv cmdlets for cross-organization tenant migration with username mapping. New-OrchUserMappingCsv generates a CSV that maps source directory users to destination directory users by searching the destination directory. Test-OrchUserMappingCsv validates the mapping. All copy cmdlets now accept the -UserMappingCsv parameter to translate user references during migration.

### Fixed
- Fixed Cloud PKCE authorize URL to use the updated UiPath Identity Server endpoint with acr_values for organization routing.

- Fixed New-OrchProcess bugs: triple enumeration of packages, Description property leaking between calls, and nullable handling.

- Fixed parameter mutation bugs and ErrorId usage across 47 files.

- Fixed Pm cmdlets race condition by converting from parallel to sequential execution when sharing cache.

- Fixed Personal workspace exclusion across FolderUser, FolderMachine, and Test cmdlets.

- Fixed OutputType attributes: corrected ActionCatalog type, removed incorrect OutputType from Copy cmdlets.

- Fixed ShouldProcess messages: typos and naming consistency.

- Removed uipath.com domain check from Document Understanding and Test Manager drive creation, enabling Automation Suite environments.

### Docs
- Rewrote all cmdlet help documentation using PlatyPS v1. 238 markdown help files with standardized descriptions, 1030+ examples, parameter documentation.

- Removed legacy PDF documentation and Japanese-language help files. All documentation is now in English markdown format.

- Added AI-oriented guide documents (Docs/01-Essentials.md, 02-CmdletReference.md, 03-MigrationGuide.md) for module usage, cmdlet reference, and tenant migration procedures.

### Breaking Changes
- Update cmdlets (Set-Orch*) now treat empty string "" as an intentional value clear. Previously, empty strings were silently ignored.

## [0.9.15.5] - 2026-03-04
- Added Get-OrchTestCaseAssertion cmdlet. Retrieves test case assertions for a given test case execution. Supports pipeline input from Get-OrchTestCaseExecution and can download screenshots using the -ScreenshotPath parameter.

- Added Get-OrchLogLocation cmdlet. Returns the log folder path for a specified drive. Useful for scripting access to log files without opening File Explorer.

- Enhanced Get-OrchTestCaseExecution with new filter parameters: -Last, -StartTimeAfter, and -StartTimeBefore. Also added -TestSetExecutionName filter, -Skip and -First pagination parameters. When -PathTestSetExecutionName is specified, the corresponding TestSetExecution is now fetched automatically if not cached.

- Fixed a bug where Get-OrchJob, Get-OrchQueueItem, and Get-OrchTestCaseExecution could fail with HTTP 400 errors when filtering by a large number of robots or test set executions. The OData filter is now automatically split into batches to stay within API limits.

- Fixed on-premises OAuth authentication failing due to an extra tenant path segment being included in the identity server URL.

- Fixed Get-OrchTestCaseExecution returning duplicate results when used as pipeline input to itself.

- Get-OrchTestSetExecution now outputs cached results with a warning message when no filter parameters are specified, consistent with other cmdlets such as Get-OrchJob and Get-OrchLog.

- Fixed Get-OrchJob compatibility with older on-premises Orchestrator versions. On API versions earlier than 12, the Machine field is excluded from the $expand clause and the ProcessType filter is omitted, preventing request errors on unsupported versions. The threshold has been confirmed up through API version 13, and will be re-evaluated when version 14 is available.

- Fixed on-premises API requests to use X-UIPATH-TenantName header instead of embedding the tenant in the URL path. Also improved Cloud base URL calculation to derive the org path dynamically instead of relying on a hardcoded domain match.

- Tab completion and path resolution now canonicalize folder and project name casing from cache across all providers (Orchestrator, Document Understanding, Test Manager).

- Fixed SpecificPriorityValue being sent to Orchestrator API versions that reject it. The threshold has been raised from ApiVersion 12 to 14, and the value is now cleared after converting to JobPriority.

- Fixed RateLimiter resource leak by adding Dispose and removing unused Release method.

## [0.9.15.4] - 2026-01-13
- Fixed Get-OrchProcess -ExportCsv not retrieving process entry points correctly.

## [0.9.15.3] - 2026-01-08
- Added Get-PmAccessAllowedMember cmdlet to retrieve partition access policy members.

## [0.9.15.2] - 2025-12-05
- Added Remove-OrchEventTrigger cmdlet.

- Added -EntryPointPath alias to -Name parameter of Get-OrchTestCaseExecution.

- Fixed Get-OrchTestCaseExecution filtering by -Name.

- Fixed Get-ChildItem not working properly when there are no folders or projects.

## [0.9.15.1] - 2025-11-30
- DateTime properties now return local time instead of UTC, even when not using the default view. Previously, local time was only displayed in the default view. This is a breaking change if you were relying on UTC timestamps.

- Improved performance by removing ScriptBlock for timezone conversion from format views.

## [0.9.14.19] - 2025-11-20
- Added Get-TmTestExecution cmdlet. Note that this cmdlet is only available on the UiPathOrchTm drive. The UiPathOrchTm drive becomes automatically available when you add the TM.* scope. You can verify this with the Get-PSDrive cmdlet.

- Adjusted the default view for Get-TmRequirement to better align with the Automation Cloud display.

- Changed the default view for Get-TmProjectPermission from list view to table view.

## [0.9.14.18] - 2025-11-17
- Added Get-OrchEventTrigger, Enable-OrchEventTrigger, and Disable-OrchEventTrigger cmdlets to manage event triggers.

## [0.9.14.17] - 2025-10-21
- Added Get-PmAuthenticationSetting cmdlet to retrieve organization authentication settings.

## [0.9.14.16] - 2025-10-09
- Added Get-OrchProcessRequirement cmdlet.

## [0.9.14.15] - 2025-09-27
- Added Remove-OrchBucketItem cmdlet.

- Fixed Import-OrchBucketItem not escaping file names, which caused incorrect names when special characters were used.

- Improved Import-OrchBucketItem to set Content-Type based on file extension.

- Enhanced Import-OrchBucketItem and Export-OrchBucketItem cmdlets to support cancellation with Ctrl+C.

- Updated Get-OrchBucketItem default view to right-align the Size column for better readability.

## [0.9.14.14] - 2025-09-22
- Added Import-OrchBucketItem cmdlet. Upload multiple files at once with wildcards or comma-separated values. You can also re-upload files downloaded with Export-OrchBucketItem while preserving the original folder structure and bucket names.

## [0.9.14.13] - 2025-09-09
- In the Add-OrchFolderUser cmdlet, the API called to search for the user specified with the -UserName parameter has been switched. This change enables usernames containing hyphens (-) to be resolved correctly and improves overall stability. As a result of this update, group names specified with -UserName are now case-sensitive.
  - From: GET /api/DirectoryService/SearchForUsersAndGroups
  - To: POST /api/Directory/BulkResolveByName/{partitionGlobalId}

- Accordingly, in the Get-OrchFolderUser cmdlet, the CSV file output with the -ExportCsv parameter now records group UserName values with case sensitivity preserved.

## [0.9.14.12] - 2025-09-04
- Added the -DisplayName parameter to the Update-PmUser cmdlet, allowing the displayName property to be updated.

## [0.9.14.11] - 2025-08-21
- Added the Export-OrchBucketItem cmdlet. This cmdlet exports files contained in storage buckets to a local folder.

  ```powershell
  # Exports all files from all buckets in the current folder to the current directory on drive c:
  Export-OrchBucketItem

  # Exports all files from the specified bucket in the current folder
  Export-OrchBucketItem MyBucket

  # Exports the specified files from all buckets in the current folder
  Export-OrchBucketItem * MyFile*, YourPic*

  # Exports all files from all buckets across the tenant to the specified local folder
  Export-OrchBucketItem -Path Orch1:\ -Recurse -Destination c:\tmp
  ```

## [0.9.14.10] - 2025-07-30
- Improved the behavior of Risk Management parameters (-WhatIf, -Confirm, -Verbose) in the Add-OrchFolderMachine cmdlet. Previously, when multiple machines were specified for the -Name parameter, these parameters applied collectively. They now apply individually to each machine.

- Added the PropagateToSubFolders column to the default view of the Get-OrchFolderMachine cmdlet.

## [0.9.14.9] - 2025-07-24
- In the previous release, the validator for the -Type parameter of the Add-OrchUser cmdlet was not functioning as expected.

- Improved the implementation of certain validators by replacing the use of runtime type information with generic type parameters.

## [0.9.14.8] - 2025-07-23
- Fixed an issue where the -Recurse parameter of the Add-DuUser cmdlet was not functioning. You can now add users to all Document Understanding projects at once, as shown below:

  Orch1Du:\> Add-DuUser -Recurse DirectoryUser user1@uipath.com, user2@uipath.com 'DU Data Annotator'

- Note: The following usage, which has always worked as intended, achieves the same result:

  Orch1Du:\> Add-DuUser -Path * DirectoryUser user1@uipath.com, user2@uipath.com 'DU Data Annotator'

- Added validators to the following parameters to ensure that errors are raised for invalid values. This is especially helpful when using UiPathOrch via PowerShell.MCP, where LLMs cannot use completers:
  - The -Type parameter of cmdlets such as Get-OrchUser and Add-OrchUser
  - The -Last parameter of cmdlets such as Get-OrchJob and Get-OrchAuditLog

## [0.9.14.7] - 2025-07-17
- The GroupName column was missing from the CSV file output by Get-PmGroupMember -ExportCsv.

- Added -Name as an alias for the -GroupName parameter in cmdlets that handle PmGroup entities. Since the group name is included in the "name" property of the entity returned from the API, this change makes it easier to work with these cmdlets in pipelines. Affected cmdlets:
  - Get-PmGroup
  - Get-PmGroupMember
  - New-PmGroup 
  - Add-PmGroupMember
  - Remove-PmGroup
  - Remove-PmGroupMember
  - Copy-PmGroup
  - Move-PmGroupMember
  - Get-PmLicensedGroup
  - Add-PmLicenseToPmLicensedGroup
  - Remove-PmLicensedGroup
  - Remove-PmLicenseFromPmLicensedGroup
  - Remove-PmAllocationFromPmLicensedGroup

## [0.9.14.6] - 2025-07-10
- Some API version checks were inadvertently left in the test entity copy cmdlets in version 0.9.14.5. These checks have now been removed.

## [0.9.14.5] - 2025-07-10
- Previously, when connecting to a tenant whose Orchestrator API version was below 18, cmdlets for managing test entities would perform no actions (i.e., no API calls were made). This behavior was incorrect. These cmdlets now function normally regardless of the API version. The affected entities include:
  - OrchTestCase
  - OrchTestSet
  - OrchTestCaseExecution
  - OrchTestSetExecution
  - OrchTestSetSchedule
  - OrchTestDataQueue
  - OrchTestDataQueueItem

  If test entities are not enabled for the tenant, running these cmdlets results in errors. These errors are harmless and can be safely ignored. In the future, if a reliable way to detect whether test entities are enabled becomes available, we plan to restore the behavior that disables these cmdlets accordingly.

- The -Name parameter was not set as mandatory for the Enable-OrchFolderMachineInherit and Disable-OrchFolderMachineInherit cmdlets. This has been corrected.

## [0.9.14.4] - 2025-07-05
- The list of personal workspace folders is no longer retrieved when connecting to a tenant configured with a confidential application. This improves connection speed.

## [0.9.14.3] - 2025-07-03
- When searching Active Directory integrated with a tenant, it is now possible to search by values other than identityName. This improves the behavior of the following cmdlets:
  - Add-OrchUser
  - Add-OrchFolderUser
  - Add-PmLicenseToPmUser
  - Search-OrchDirectory

- For the following cmdlets, completion suggestions did not work as expected when pressing Ctrl+Space or Tab with input enclosed in double quotes:
  - Add-OrchFolderUser
  - Add-PmGroupMember
  - Add-PmLicenseToPmUser
  - Add-PmLicenseToPmLicensedGroup
  - Search-OrchDirectory

## [0.9.14.2] - 2025-07-01
- Calls to the GET /api/DirectoryService/SearchForUsersAndGroups endpoint are now made with appropriate rate limiting to respect the API quota. As a result, CSV files containing a large number of users can now be successfully imported using the following cmdlets:
  - Add-OrchUser
  - Add-OrchFolderUser
  - Copy-OrchUser
  - Add-PmLicenseToPmUser
  - Copy-Item

## [0.9.14.1] - 2025-06-30
- The *-Du* and *-Tm* cmdlets now also use the SessionState of their PSCmdlet context. This improves robustness.

## [0.9.14.0] - 2025-06-28
- When used together with PowerShell.MCP, the current location could sometimes not be resolved correctly. This issue was caused by using a cached SessionState in both the context of the PSCmdlet and external components such as parameter completers. The implementation has been modified so that the PSCmdlet context now refers to its own SessionState, resolving the issue.

## [0.9.13.6] - 2025-06-27
- When copying a trigger from a classic folder using the Copy-OrchTrigger cmdlet, the associated machine is now also taken into consideration. Robot accounts were already handled as of version 0.9.13.4, and this change complements that enhancement.

## [0.9.13.5] - 2025-06-27
- The Export-OrchLibrary cmdlet did not correctly resolve the current location when only a drive name was specified for the -Destination parameter. The following usage is now supported:

  ```powershell
  # Exports to the current location of the C: drive:
  Export-OrchLibrary -Path Orch1: YourLibrary 1.0.1 c:

  # Paths on FileSystem PSDrives, such as Temp:, are now handled correctly
  Export-OrchLibrary -Path Orch1: YourLibrary 1.0.1 temp:

  # If -Destination is omitted, exports to the current location of the last-used FileSystem drive:
  Export-OrchLibrary -Path Orch1: YourLibrary 1.0.1
  ```

  Note: This issue had already been addressed for Export-OrchPackage in version 0.9.9.1, but the fix for Export-OrchLibrary had been unintentionally omitted until now.

## [0.9.13.4] - 2025-06-26
- When copying a trigger using the Copy-OrchTrigger cmdlet, if the source folder is a classic folder, the ExecutorRobots property of the destination trigger is now constructed by referencing the classic robot from the source.

## [0.9.13.3] - 2025-06-26
- Improved the behavior of the New-OrchProcess cmdlet.
  - When the -EntryPoint parameter is specified, execution could fail in folders with a feed.
  - When the -Version parameter is not specified, the latest version is now selected automatically.

- The Remove-OrchPackage cmdlet did not previously clear the package cache after execution.

- In cmdlets that update entities, such as Update-OrchTrigger, even for parameters that require resolving names to IDs, omitted parameters no longer overwrite existing values with null. Existing values are now preserved instead.

## [0.9.13.2] - 2025-06-21
- The caches for PmLicensedUser and PmLicensedGroup are now also shared across tenants (PSDrives) that belong to the same organization.

## [0.9.13.1] - 2025-06-21
- The cache for PmGroup is now also shared across tenants (PSDrives) that belong to the same organization.

## [0.9.13.0] - 2025-06-20
- The caches for PmUser, PmRobotAccounts, PmExternalClients, and PmExternalApiResources are now shared across tenants (PSDrives) that belong to the same organization. This change improves performance, reduces memory usage, and ensures consistent behavior when working with multiple tenants within the same organization. Note that caches for other organization-level entities, such as PmGroup, are still managed separately per PSDrive.

- A ReleaseNotes.txt file has been added to the module installation folder. You can navigate to this folder using the Set-OrchLocation cmdlet.

## [0.9.12.12] - 2025-06-18
- The completer for the -EntryPoint parameter of New-OrchProcess did not work as expected when a non-latest version was specified for the -Version parameter.

## [0.9.12.11] - 2025-06-14
- Automation Cloud organization-user creation and deletion API has been deprecated, causing the Get-PmUser, Remove-PmUser, Update-PmUser and Copy-PmUser cmdlets to stop working. These cmdlets now invoke the new private API (version 19.0 remains unchanged), restoring correct operation.

- The New-PmUser, Remove-PmUser, Update-PmUser and Copy-PmUser cmdlets now clear the PmUser and PmGroup caches after execution to ensure data consistency.

## [0.9.12.10] - 2025-06-12
- Made HTTP log output asynchronous, improving performance.

- Updated the module manifest (UiPathOrch.psd1) so that RootModule now points to the .dll, slightly reducing Import-Module time.

- Changed the Get-OrchJob cmdlet to no longer support wildcards for the -State parameter; specifying an invalid state now throws a runtime error to prevent LLMs from passing unsupported values.

## [0.9.12.9] - 2025-06-06
- In entities returned from the Web API, fields that should have been Guids were sometimes returned in a non-Guid format, causing JSON deserialization to fail. Therefore, all of those fields have been changed to the string type. As a result, the reliability of JSON deserialization has been improved.

## [0.9.12.8] - 2025-06-06
- Corrected the CSV output of Get-OrchTrigger -ExportCsv, which had invalid values in the ExecutorRobots column.

- Enabled specifying machines inherited from a parent folder with the -MachineRobots parameter of Update-OrchTrigger.

- The validity check for tenant URLs specified in the configuration file was incorrect, causing URLs such as https://orchestrator.local/ to be mistakenly treated as invalid. MSI Orchestrator URLs can indeed take this form.

- Introduced a Get-OrchHelp cmdlet for LLM with MCP scenarios, intended to allow an LLM to learn how to use the UiPathOrch module. Please try the PowerShell.MCP module: https://www.powershellgallery.com/packages/PowerShell.MCP

## [0.9.12.7] - 2025-06-02
- In Get-OrchUser -ExportCsv, if an Exp* property (for example, ExplicitMayHaveUserSession or ExplicitMayHaveRobotSession) is null, the corresponding May* column (for example, MayHaveUserSession or MayHaveRobotSession) now falls back to its original value.

## [0.9.12.6] - 2025-05-20
- When copying queues using the Copy-Item or Copy-OrchQueue cmdlet, if the source queue does not have StaleRetention policy configured, the destination queue is now automatically set to Delete as the StaleRetentionAction and 180 as the StaleRetentionPeriod.

- The Update-OrchUser cmdlet could fail with an error when ExecutionSetting parameters (-ES_*) were specified. This was because the ExecutionSetting values were applied to both the UnattendedRobot and RobotProvision properties of the user, regardless of whether those properties were present. This behavior has been adjusted: -ES_* parameters are now only applied to UnattendedRobot and RobotProvision if they are not null.

## [0.9.12.5] - 2025-05-18
- Added support for the -Name (alias: -FirstName) and -Surname (alias: -LastName) parameters to the Update-OrchUser cmdlet, enabling user name updates. Please note that these parameters are effective only in MSI Orchestrator. In Automation Cloud, specifying these parameters has no effect.

## [0.9.12.4] - 2025-05-17
- The Add-OrchUser cmdlet could previously fail when attempting to add robot accounts. This issue has been resolved by explicitly setting the following property values when adding a robot account:

  - "MayHavePersonalWorkspace": false
  - "MayHaveRobotSession": false
  - "MayHaveUnattendedSession": true
  - "MayHaveUserSession": false

## [0.9.12.3] - 2025-05-16
- Folder cache was not properly cleared in some cases after executing Clear-OrchCache, or after creating or deleting folders. This issue was introduced in version 0.9.12.2.

- Copy-Item and Copy-OrchQueue failed to copy queues from Automation Cloud to MSI Orchestrator. This issue was introduced in version 0.9.10.7.

- New cmdlets Copy-OrchQueueItem and Remove-OrchQueueItem have been added.
  - Copy-OrchQueueItem copies all queue items with the status New to a queue with the same name in a different folder, and outputs the items that were successfully copied. The output can be piped to Remove-OrchQueueItem to remove those items from the source queue, preventing duplicate transaction processing.

  - Remove-OrchQueueItem outputs any items that failed to be removed. These can be exported to a CSV file using Export-Csv, and later re-imported to retry deletion. To use Remove-OrchQueueItem independently, specify the queue name and the IDs of the items to remove.

- Below is an example of using the Copy-OrchQueueItem and Remove-OrchQueueItem cmdlets:
  - To move items from the MyQueue queue in the \Shared folder to a queue with the same name in the \dst folder:
    PS Orch1\Shared> Copy-OrchQueueItem MyQueue \dst | Remove-OrchQueueItem | Export-Csv c:itemsToRemove.csv -Encoding utf8BOM

  - To move items from all queues in one tenant to the corresponding queues in another tenant with the same folder structure:
    PS Orch1:\> Copy-OrchQueueItem -Recurse * Orch2:\ | Remove-OrchQueueItem | Export-Csv c:itemsToRemove.csv -Encoding utf8BOM

- Note: The Copy-OrchQueueItem cmdlet does not copy the queues themselves. If the destination folder does not contain a queue with the same name, you need to copy the queues beforehand using the Copy-OrchQueue cmdlet. Keep in mind that Copy-OrchQueue copies only the queue definitions. It does not copy the items contained in the queues.
  - To copy all queues in the \Shared folder to the \dst folder:
    PS Orch1\Shared> Copy-OrchQueue * \dst

  - To copy all queues in a tenant to another tenant that has the same folder structure:
    PS Orch1:\> Copy-OrchQueue -Recurse * Orch2:\

- To ensure safe operation, it is strongly recommended to disable triggers and stop automation processes in both source and destination folders before copying queue items.
  - To disable all triggers in both Orch1: and Orch2::
    PS> Disable-OrchTrigger -Path Orch1:\,Orch2:\ -Recurse *

## [0.9.12.2] - 2025-05-02
- Fixed an issue where CSV files generated by Get-OrchAsset -ExportCsv became invalid if the asset description contained commas.

- Fixed an issue where the folder output order was incorrect when using Get-ChildItem -Recurse or specifying the -Recurse parameter with other cmdlets (such as Get-OrchAsset or Get-OrchProcess), if the target was a Personal Workspace containing subfolders.
  - Note: The Personal Workspace can contain subfolders if a Solution has been deployed within it.

- You can now use the proxy settings configured in Internet Options. To enable this, update the configuration file as follows:

  "Proxy": {
    "UseDefaultWebProxy": true,
    "Enabled": true
  },

  - Other properties within the "Proxy" section, such as "Url" and "BypassProxyOnLocal", can remain unchanged. These properties will be ignored when "UseDefaultWebProxy" is set to true.

## [0.9.12.1] - 2025-04-25
- Added Copy-PmGroup and Copy-PmExternalApplication cmdlets.

- The following cmdlets are now available for copying organization entities. When all of these cmdlets are executed, the final set of entities created in the destination will be the same, regardless of the order in which the cmdlets are run:
  - Copy-PmUser
  - Copy-PmRobotAccount
  - Copy-PmExternalApplication 
  - Copy-PmGroup

- All of these cmdlets share the same usage pattern. For example, the following command copies all local users from Orch1: to Orch2:

  PS Orch1:\> Copy-PmUser * Orch2: -WhatIf

  - If the output looks correct, remove the -WhatIf switch and run the command again.

  - Note: If Orch1: and Orch2: belong to the same organization, no action will be taken.

- Copy-PmUser, Copy-PmRobotAccount, and Copy-PmExternalApplication automatically add copied entities to groups with the same name in the destination. If no such group exists, one is automatically created.

- Copy-PmGroup automatically adds local users, robot accounts, external applications, directory users, and directory groups with the same name to the copied group. However, if such entities with the same names do not exist in the destination, they will not be created automatically.

- Added Remove-PmExternalApplication cmdlet.
  - Note: External applications currently in use for the UiPathOrch connection cannot be deleted unless the -Force switch is specified.

- Updated Remove-PmUser to prevent deletion of users currently used for connecting via non-confidential apps in UiPathOrch.

- Fixed an issue where New-OrchProcess did not work in environments using API versions earlier than 19. This issue was introduced in version 0.9.10.9.
  - Note: You can check the Web API version of the target Orchestrator using the Get-OrchPSDrive cmdlet.

- Triggers copied with Copy-OrchTrigger or Copy-Item are now always created as disabled, even if the source trigger is enabled.

- When using the Orch-UpdateUser cmdlet with parameters that modify ExecutionSettings (such as -ES_TracingLevel or -ES_StudioNotifyServer), the settings were previously applied only to the user's UnattendedRobot property. Now, the cmdlet also applies the same values to the user's RobotProvision property. Additionally, these property updates are no longer applied to users whose Type is DirectoryExternalApplication.

## [0.9.12.0] - 2025-04-14
- Cmdlets whose noun names begin with OrchPm (such as Get-OrchPmUser) can now also be used with PSDrives provided by the UiPathOrchDu and UiPathOrchTm providers. These drives are automatically mounted when the corresponding scopes (Document Understanding and Test Manager, respectively) are configured in the settings file. After importing the UiPathOrch module, you can verify the mounted drives using the Get-PSDrive cmdlet.

- Along with this update, the cmdlet names with the OrchPm noun prefix have been renamed to use the shorter Pm prefix instead. For example, Get-OrchPmUser is now renamed to Get-PmUser. We apologize for any inconvenience caused by this change.

## [0.9.11.4] - 2025-04-12
- The Copy-OrchPmRobotAccount cmdlet now automatically creates groups with the same names in the target organization if the groups to which the robots being copied belong do not already exist there.

## [0.9.11.3] - 2025-04-11
- Starting with version 0.9.9.7, you can add a UiPathOrch PSDrive using the New-PSDrive cmdlet. Version 0.9.11.3 (this release) adds support for using a personal access token (PAT) via the new -AccessToken parameter. This allows you to mount a PSDrive without a configuration file or an external app registration:

  PS> New-PSDrive -PSProvider UiPathOrch -Name Orch1 -Root https://cloud.uipath.com/YOUR_ORGANIZATION/YOUR_TENANT -AccessToken YOUR_ACCESS_TOKEN -OAuthScope "OR.Folders OR.Users OR.Settings"

  - For the -AccessToken parameter, specify either a personal access token or a bearer token obtained through another external application connection.

  - Please note that the parameter name for specifying the scopes is -OAuthScope, not -Scope.

  - You must run Import-Module UiPathOrch before executing the New-PSDrive cmdlet.

  - If no configuration file exists when the module is imported, one is automatically created and opened in Notepad. To suppress this behavior, set the environment variable UIPATHORCH_SUPPRESS_CONFIG_CREATION to 1 before importing UiPathOrch. This feature was introduced in UiPathOrch 0.9.9.7.

- Added the -Robot filter parameter to the Get-OrchJob cmdlet. Wildcards are supported.
  - The robot names specified in the -Robot parameter of Get-OrchJob can also be constructed from the output of Get-OrchRobot. For example:

    PS Orch1:\Shared> Get-OrchJob -Robot (Get-OrchRobot | ? Type -eq Unattended | select -ExpandProperty Name) -State Successful -OrderBy EndTime

- Included the robot Name in the default view of the Get-OrchRobot cmdlet.

- The roleAssignmentDtos property, which belongs to the DuUser entity, was not properly expanded when the output of the Get-DuUser cmdlet was piped to ConvertTo-Json.

- Operations on the Document Understanding entity cache were not thread-safe.

## [0.9.11.2] - 2025-04-05
- You can now connect to a tenant using a personal access token. Please configure the PSDrive in your settings file as follows:

"PSDrives": [
  {
    "Name": "Orch1",
    "Root": "https://cloud.uipath.com/YOUR_ORGANIZATION/YOUR_TENANT",
    "AccessToken": "YOUR_PERSONAL_ACCESS_TOKEN",
    "Scope": "OR.Folders.Read OR.Settings.Read OR.Users.Read",
    "Enabled": true
  }
]

- The following changes were made to prevent meaningless errors from appearing when copying entities:
  - In the Copy-OrchRole and Copy-Item cmdlets, if the source role is static and a role with the same name already exists in the destination tenant, the role is now skipped.  

  - In the Copy-OrchCredentialStore cmdlet, if the source credential store is "Orchestrator Database" and a credential store with the same name exists in the destination, the credential store is now skipped.

## [0.9.11.1] - 2025-04-01
- Improved the behavior of the Add-OrchPmGroupMember cmdlet.
  - When more than 21 usernames were specified simultaneously with the -UserName parameter, the operation would fail. Since this cmdlet aggregates multiple rows from the imported CSV file before calling the API, this issue could occur in practice.

  - This issue was due to restrictions of the following endpoint: POST /api/Directory/BulkResolveByName/{partitionGlobalId}

  - When calling this endpoint with a large number of usernames, the call is now automatically split into batches of 20 users to work around this limitation.

- In the provider for UiPathOrchDu (the Document Understanding PS drive), outputs from Get-ChildItem and from other cmdlets that use the -Recurse parameter (such as Get-DuUser) are now sorted by project name.

- For the -Name parameter of the Remove-DuRoleFromDuUser cmdlet, it was previously required to pass the displayName. However, in the Name column of Get-DuUser -ExportCsv, the email is output for users while groups and apps output the displayName. To maintain consistent behavior, when removing a user from a project using Remove-DuRoleFromDuUser, the -Name parameter now requires specifying the user's email.

## [0.9.11.0] - 2025-03-31
- The Copy-Item cmdlet (alias: copy) now copies not only folder entites but also tenant entities. With this change, a lift & shift tenant migration can be completed with a single command:

  PS> copy src:\ dst:\ -Recurse

- When copying the root folder of source tenant to the root folder of destination tenant, Copy-Item copies all tenant entities. These tenant entities include:
  - Libraries
  - Packages
  - Credential Stores
  - Roles
  - Users
  - Machines
  - Calendars
  - Webhooks

  Note that the process for copying the tenant entities mentioned above shares its implementation with cmdlets such as Copy-OrchLibrary and Copy-OrchPackage.

- Below are some examples of executing the Copy-Item cmdlet (copy is an alias for Copy-Item):
  - To copy all tenant entities and all folders:
    PS> copy src:\ dst:\ -Recurse

  - Select the types of tenant-level entities you want to copy, and the folders you wish to include:
    PS> copy src:\ dst:\ -Recurse -Confirm

  - To copy all tenant entities (without copying folders):
    PS> copy src:\ dst:\

  - To copy all folders (without copying tenant entities) Note that in this example, the src:\ root folder itself is not included in 'src:\*':
    PS> copy src:\* dst:\ -Recurse

  - Copy only all folders, without copying any tenant-level entities and the entities contained in the folders:
    PS> copy Orch1:\ Orch2:\ -Recurse -ExcludeEntities

- For detailed instructions on tenant migration and how to use the Copy-Item cmdlet, please refer to the user guide pdf around page 42 in the module's installation directory. To navigate to the installation directory, run the Set-OrchLocation cmdlet after importing this module.

- The Copy-OrchLibrary cmdlet incorrectly copied all libraries regardless of the names specified with the -Id parameter. This bug was introduced in version 0.9.7.10.

## [0.9.10.9] - 2025-03-27
- Two parameters, -A4R_Enabled and -A4R_HealingEnabled, have been added to the New-OrchProcess and Update-OrchProcess cmdlets.

- Additionally, two columns, A4R_Enabled and A4R_HealingEnabled, have been added to the CSV file output by Get-OrchProcess -ExportCsv. This CSV file can be imported using the New-OrchProcess and Update-OrchProcess cmdlets.

## [0.9.10.8] - 2025-03-26
- The New-OrchPmUserBulk cmdlet has been renamed to New-OrchPmUser. We apologize for any inconvenience this change may cause.

- The New-OrchPmUser cmdlet now automatically creates groups with the specified name if the name provided to the -GroupName parameter does not contain wildcard characters and no existing group matches the name.

- The Get-OrchPmUser cmdlet now supports the -ExportCsv parameter. The CSV file generated with this parameter can be imported using the New-OrchPmUser cmdlet.

- The -Name parameter completer now works as expected for the following cmdlets:
  - New-OrchBucket
  - New-OrchMachine
  - New-OrchQueue
  - New-OrchTrigger
  - New-OrchPmGroup

## [0.9.10.7] - 2025-03-18
- Properties have been added to several entity types to align with Automation Cloud API version 19.0.

- Modified the Copy-Item, Copy-OrchProcess, Copy-OrchQueue, New-OrchProcess, Update-OrchProcess, New-OrchQueue, and Update-OrchQueue cmdlets:
  - In Automation Cloud tenants, processes and queues can no longer be created with RetentionAction set to "None". As a result, these cmdlets will now automatically replace "None" with "Delete" if specified.

- The Get-OrchProcess -ExportCsv and Get-OrchQueue -ExportCsv now include the following three columns in the generated CSV files:
  - StaleRetentionAction
  - StaleRetentionPeriod
  - StaleRetentionBucket

  - The New-OrchProcess, Update-OrchProcess, New-OrchQueue, and Update-OrchQueue cmdlets now support parameters with the same names as the newly added CSV columns.

- Improvements to the Update-OrchProcess cmdlet:
  - When specifying -EntryPoint parameter, its EntryPointId was incorrectly being set to RetentionBucketId.

  - The -RetentionBucket parameter's completer no longer displays read-only storage buckets.

- Fix for Get-OrchQueue -ExportCsv:
  - Previously, retention policies were not included in the exported CSV.

- Configuration validation improvement:
  - A warning is now displayed if the AppId specified in the configuration file is invalid (e.g., an empty string or not in GUID format).

## [0.9.10.6] - 2025-03-14
- Some parameters of update-related cmdlets did not support CSV file imports, such as the -Path parameter of the Set-OrchAsset cmdlet.

- Additionally, almost all Get-related cmdlets did not support CSV file imports. All affected cmdlets, including Get-OrchAsset and Get-OrchPackage, have been updated to allow imports from CSV files.

- Please note that, at this time, switch parameters do not support CSV imports.

## [0.9.10.5] - 2025-03-12
- The -ExportCsv parameter of the Get-OrchUser cmdlet now outputs the values of Explicit* in the May* columns of the generated CSV file. It appears that Explicit* contains individual user settings, whereas the May* columns reflect the results of the union of privileges model (which includes both the user's permissions and those of the groups the user belongs to). Since the CSV file generated by the -ExportCsv parameter is intended for import using the Add-OrchUser / Update-OrchUser cmdlets, having the Explicit* values in the May* columns ensures consistent behavior.

- Added the Get-OrchUserPrivilege cmdlet. This cmdlet corresponds to the information displayed in the Summary card on the user editing screen after the introduction of the union of privileges model in the web interface. Please note that the Web API called by this cmdlet is currently private, so there is a possibility that this cmdlet may stop working in the future.

## [0.9.10.4] - 2025-03-08
- The Add-DuRoleToDuUser cmdlet has been renamed to Add-DuUser. Additionally, this cmdlet now allows adding directory users and groups to projects.

- The -ExportCsv parameter has been added to the Get-DuUser cmdlet. The CSV file generated using this parameter can be imported with the Add-DuUser cmdlet. Please note that the import destination is the project specified in the Path column of the CSV file. This can be overridden by specifying the -Path parameter in the command line. Use the following command:

  PS Orch1Du:\YourProj> Import-Csv c:ExportedDuUsers.csv | Add-DuUser -Path . -WhatIf

- The Path property values in entities output by the Get-DuUser, Get-DuDocumentType, Get-DuClassifier, and Get-DuExtractor cmdlets were incorrect.

- The output format of the Get-OrchPmGroupMember cmdlet could be inconsistent.

- The Add-OrchPmGroupMember cmdlet did not always function as intended.

- The Update-OrchUser cmdlet now allows unassigning all roles from users.
  - To unassign all roles from specified user:
    PS Orch1:\> Update-OrchUser <user name> -Roles ""

  - To unassign all roles from all users, robots, groups and applications:
    PS Orch1:\> Update-OrchUser * -Roles ""

  - To unassign all roles from users only (excluding robots, groups, and applications):
    PS Orch1:\> Get-OrchUser -Type DirectoryUser | select UserName | Update-OrchUser -Roles ""

## [0.9.10.3] - 2025-02-26
- Improved the behavior of the Add-OrchUser cmdlet.
  - Fixed an issue where the -MayHaveUserSession parameter was not functioning.

  - Added the -IsExternalLicensed parameter.

  - Previously, the following parameters were not included in the payload when not specified. This has been changed so that they are now automatically included as false when not specified. This change makes the default values more intuitive and user-friendly in the Union of privileges model, where false is a more natural default. Additionally, this change aligns the behavior with the web interface.
    - -MayHaveRobotSession
    - -MayHaveUnattendedSession
    - -MayHavePersonalWorkspace
    - -MayHaveUserSession
    - -RestrictToPersonalWorkspace
    - -IsExternalLicensed

- In line with the above changes, the -ExportCsv parameter of the Get-OrchUser cmdlet has been modified to include the IsExternalLicensed column in the output.

- Added the -IsExternalLicensed parameter to the Update-OrchUser cmdlet also.

## [0.9.10.2] - 2025-02-25
- HTTP logging is now available.
  - Add the following to the global settings in the configuration file. This can be overridden in each PSDrive setting.
    "Logging": {
      "Level": "Info",
      "Enabled": true
    }

  - The following values can be specified for Level:
    - Error: Outputs logs equivalent to Verbose only when the response status is not 200.
    - Info: Outputs a one-line summary for all requests and responses.
    - Trace: Outputs only request headers that contain "UIPATH" in their name, along with the request body and response body.
    - Verbose: Outputs all request headers, request bodies, response headers, and response bodies.

  - The folder where logs are output can be opened using the Open-OrchLogLocation cmdlet.

- The completer for the -InputArguments parameter of Start-OrchJob cmdlet now functions correctly.

- Fixed an issue where an incorrect message was displayed when an error occurred during library and package downloads.

- The Get-OrchPSDrive cmdlet did not output automatically configured HttpListener when HttpListener was not specified in the configuration file.

## [0.9.10.1] - 2025-02-15
- The Add-DuRoleToDuUser and Remove-DuRoleFromDuUser cmdlets have been added.  
  - These cmdlets are used to assign and remove roles for users in Document Understanding projects.

  - Please note that these cmdlets operate on folders (projects) in the PS drives of the UiPathOrchDu provider as their target.  

  - The PS drives of the UiPathOrchDu provider are automatically mounted when scopes starting with Du are specified in the configuration file.

## [0.9.10.0] - 2025-02-14
- It now works with PowerShell 7 on Linux. Its functionality was verified on Ubuntu.

- The configuration file template's newline characters were set to CRLF, but have been changed to LF.

## [0.9.9.7] - 2025-02-12
- The New-PSDrive cmdlet is now supported, allowing you to connect to a PSDrive for a tenant not listed in the configuration file. Use the following command:

  PS> New-PSDrive [-Name] <driveName> [-PSProvider] UiPathOrch [-Root] <tenant url> -AppId <appId> -AppSecret <appSecret> -OAuthScope "OR.Users OR.Folders"

  - Parameter names enclosed in square brackets can be omitted. Note that the New-PSDrive cmdlet has a built-in -Scope parameter, which only accepts Global, Local, or Script. Therefore, use the -OAuthScope parameter instead of -Scope to specify the Scope.

  - Additionally, parameters not specified in the New-PSDrive cmdlet will be automatically supplemented from the global settings in the configuration file, if available.

- When executing Import-Module UiPathOrch, if the configuration file does not exist, it is automatically created and opened in Notepad. However, this behavior can be inconvenient when running UiPathOrch scripts in unattended environments. To suppress this behavior, set the environment variable UIPATHORCH_SUPPRESS_CONFIG_CREATION to 1. In this case, use the New-PSDrive cmdlet to connect to a tenant.

- There were some items in the global settings of the configuration file that were not effective, such as Root and AppId. Now, all items that can be specified for a PSDrive can also be included in the global settings.

## [0.9.9.6] - 2025-02-11
- Comments can now be written in the configuration file.

- As a result, the explanations previously written in the `Description` field of the configuration file template have been moved to comments.

- The configuration file template has been localized. It currently supports the following seven languages:  
  - German
  - English
  - French
  - Japanese
  - Korean
  - Romanian
  - Turkish

- The configuration file must be encoded in UTF-8. To ensure this, a UTF-8 BOM (Byte Order Mark) has been added to the configuration file templates. This should help prevent character corruption when adding local characters to the configuration file.

- To obtain the configuration file template, delete (or rename for backup) the existing configuration file and then run Import-Module UiPathOrch. If no configuration file exists, it will be automatically created from the template.

## [0.9.9.5] - 2025-02-07
- If the Scope was too long in the configuration file, the system failed to connect to the tenant. To address this, we have added a process to automatically shorten the Scope appropriately.
  - If both OR.XXX.Read and OR.XXX.Write are present, they will be replaced with OR.XXX.

  - If OR.XXX is included, OR.XXX.Read and OR.XXX.Write will be excluded.

- Note that the shortened Scope is not automatically written back to the configuration file. To check the shortened Scope, run the following command:
  PS> Get-OrchPSDrive <drive name> | select -ExpandProperty Scope

- Additionally, Get-OrchPSDrive cmdlet outputs various drive-related information, such as BearerToken, TenantId, and PartitionGlobalId. You can retrieve this information with:
  PS> Get-OrchPSDrive | select *

  - This behavior remains unchanged from previous versions.

- If a candidate displayed by the completers contains a comma, it is now automatically enclosed in single quotes.

## [0.9.9.4] - 2025-02-01
- Added the -HostFeed switch parameter to the following cmdlets. When specified, it retrieves library packages from the host feed.
  - Get-OrchLibrary
  - Get-OrchLibraryVersion

## [0.9.9.3] - 2025-01-31
- The Get-OrchLog cmdlet now includes the -JobKey parameter, making it easier to retrieve logs for a specific job.
  - The completer for the -JobKey parameter suggests cached job Key values as candidates.

  - The -JobKey parameter also has an alias, -Key, so you can execute this cmdlet in the following way as well:

    PS Orch1:\Shared> Get-OrchJob -First 1 | Get-OrchLog

    This works because the Path and Key properties of the job entity are redirected to the parameters of Get-OrchLog with the same names.

## [0.9.9.2] - 2025-01-27
- Improved Get-OrchTrigger cmdlet:
  - Fixed an issue where the ExecutorRobots property of triggers could not be retrieved. This required calling an additional endpoint:
    GET /odata/ProcessSchedules/UiPath.Server.Configuration.OData.GetRobotIdsForSchedule(key={processScheduleId}) 

  - When the -ExpandDetails or -ExportCsv switch parameter is specified, the above endpoint is called along with following endpoint. The behavior of calling this endpoint remains unchanged from previous versions:
    GET /odata/ProcessSchedules({processScheduleId})

  - As part of this fix, the CSV file output by Get-OrchTrigger -ExportCsv now include an ExecutorRobots column. Additionally, the MachineRobots column is now serialized in a more appropriate format.

  - Triggers are no longer retrieved from personal workspace folders when the Orchestrator Web API version is below 12, as attempting to do so would result in an error.

- Improved New-OrchTrigger and Update-OrchTrigger cmdlets:
  - Added the -ExecutorRobots parameter, allowing better reflection of trigger dynamic allocation and account mapping information.

  - Enhanced the completers for the -ExecutorRobots and -MachineRobots parameters.
    - For New-OrchTrigger, the completers display available combinations of values, and multiple values can be specified using a comma-separated format.
    - For Update-OrchTrigger, the completers show the values configured for the specified triggers.

- Improved Copy-OrchTrigger and Copy-Item cmdlets:
  - Improved the ability to copy trigger dynamic allocation and account mapping information. However, to fully copy these, the destination folder must have the appropriate robots and sessions configured.

  - Fixed an issue where copying a trigger with a StopProcessDate in the past would fail. Now, if the date is in the past, it is removed, and the trigger is copied with Enabled set to false.

  - When copying queue triggers, the operation now fails if a queue with the same name does not exist in the destination folder.

  - The Copy-Item cmdlet now copies entities in alphabetical order by their names.

- Fixed an issue in the Copy-OrchCalendar cmdlet where all calendars were copied regardless of the value specified in the -Name parameter.

- Improved Add-OrchFolderMachine cmdlet:
  - When the target folder is a personal workspace folder, the cmdlet now skips processing. For example, when adding a machine to all folders directly under the root, unnecessary errors are no longer output:

    PS Orch1:\> Add-OrchFolderMachine -Path * MyMachine

- Improved Get-ChildItem cmdlet (alias: dir):
  - When the Orchestrator API version is outdated and does not return the FolderType property, this cmdlet now sets this property to either Personal or Standard (simulated). This is useful when writing .ps1 scripts to process folders.

- Addressed an issue where inappropriate warnings about OAuth scopes were output when connecting to Orchestrator without OAuth support using a username and password.

- Added three cmdlets for searching the directory service. Each cmdlet corresponds to a different endpoint:
  - Search-OrchDirectory cmdlet
    Endpoint: GET /api/DirectoryService/SearchForUsersAndGroups

  - Search-OrchPmDirectory cmdlet
    Endpoint: GET /api/Directory/Search/{partitionGlobalId}

  - Resolve-OrchPmDirectoryNameBulk cmdlet
    Endpoint: POST /api/Directory/BulkResolveByName/{partitionGlobalId}

## [0.9.9.1] - 2025-01-15
- The Get-OrchPmGroupMember cmdlet has been added.
  - This cmdlet outputs the same content as the existing Get-OrchPmGroup -ExpandMembers.

  - As part of this change, the -ExpandMembers parameter has been removed from the Get-OrchPmGroup cmdlet, and the functionality to expand members has been migrated to the Get-OrchPmGroupMember cmdlet.

  - This update enables more intuitive operations, as follows:
    - The output of Get-OrchPmGroup -ExportCsv can be imported into the New-OrchPmGroup cmdlet.
    - The output of Get-OrchPmGroupMember -ExportCsv can be imported into the Add-OrchPmGroupMember cmdlet.

- The Export-OrchPackage cmdlet has been improved.
  - When a relative path for the -Destination parameter is specified, the path was previously resolved using the process's current working directory, which could lead to unintended behavior.

  - The relative path is now correctly resolved using the current location of the PSDrive.

  - For example, the following command previously failed to write the packages to the correct location. This issue has now been resolved. The first wildcard represents the package name, and the second wildcard represents the version number:

    PS Orch1:\> Export-OrchPackage -Recurse * * c:

  - If the -Destination parameter is not specified, the packages are exported to the current location of the last-used FileSystem drive. This behavior remains unchanged from previous versions.

- The Import-OrchLibrary and Import-OrchPackage cmdlets have also been improved.
  - These cmdlets previously did not function correctly when a relative path was specified for the -Source parameter.

## [0.9.9.0] - 2025-01-13
- Several cmdlets with the verb Add have been renamed to use the verb New. When these cmdlets were initially created, the verb Add was chosen to align with the terminology used in the Orchestrator web interface, as it was considered more intuitive at the time. However, as the number of cmdlets increased, it was determined that New and Add should be used appropriately based on their functionality. We apologize for any inconvenience caused by this change.

- List of cmdlets renamed to use the verb New:
  - Add-OrchMachine -> New-OrchMachine
  - Add-OrchBucket -> New-OrchBucket
  - Add-OrchProcess -> New-OrchProcess
  - Add-OrchQueue -> New-OrchQueue
  - Add-OrchTrigger -> New-OrchTrigger
  - Add-OrchPmUserBulk -> New-OrchPmUserBulk
  - Add-OrchPmGroup -> New-OrchPmGroup

List of cmdlets where the verb was not changed:
  - Add-OrchUser 
  - Add-OrchCalendarDate
  - Add-OrchMachineClientSecret
  - Add-OrchFolderMachine
  - Add-OrchFolderUser
  - Add-OrchRoleToFolderUser
  - Add-OrchAssetLink
  - Add-OrchPmGroupMember
  - Add-OrchPmLicenseToPmLicensedGroup
  - Start-OrchJob

- The above changes are only renaming the cmdlets, and their functionality remains completely unchanged. If you wish to use the cmdlets with their old names, you can set aliases. Aliases can be configured as follows:

  PS> Set-Alias Add-OrchProcess New-OrchProcess

- To configure the alias automatically when the PowerShell console starts, you can add the above command to your profile script. To edit the profile script, execute the following in the PowerShell console:

  PS> notepad $profile

## [0.9.8.24] - 2025-01-13
- When an SSL error, such as the absence of an installed certificate, occurs, the process can now continue by ignoring the error. To ignore SSL errors, add the following to the PSDrive in the configuration file:
  "IgnoreSslErrors": true

- The Add-OrchFolderUser cmdlet now displays an appropriate message if it fails to retrieve roles.

- The Copy-Item and Copy-OrchFolderMachine cmdlets now display an appropriate message if a machine with the same name is already assigned to the destination folder.

- Some operations failed when the target Orchestrator version was outdated. These issues have been resolved, and the cmdlets now handle operations appropriately based on the API version. The correspondence between cmdlets and API versions is as follows:

  - Add-OrchQueue:
    - ApiVer <  16: Does not set RetentionAction and RetentionPeriod, and Calls POST /odata/QueueDefinitions
    - ApiVer >= 16: Sets RetentionAction and RetentionPeriod, and Calls POST /odata/QueueDefinitions/UiPath.Server.Configuration.OData.CreateQueue

  - Get-OrchProcess -ExpandDetails, Update-OrchProcess, Copy-OrchProcess, Copy-Item:
    - ApiVer <  17: Does not call GET /odata/ReleaseRetention({releaseId})
    - ApiVer >= 17: Calls GET /odata/ReleaseRetention({releaseId})

  - Add-OrchProcess, Copy-Item:
    - ApiVer <  17: Calls POST /odata/Releases
    - ApiVer >= 17: Calls POST /odata/Releases/UiPath.Server.Configuration.OData.CreateRelease

  - Get-OrchTestCase, Get-OrchTestSet, Get-OrchTestSetSchedule, Get-OrchTestSetExecution:
    - ApiVer <  18: No action is taken.
    - ApiVer >= 18: Retrieve entities.

## [0.9.8.23] - 2025-01-03
- Added the Redo-OrchQueueItem cmdlet, which retries transaction items by specifying the queue name and the item IDs. It retries only retryable items, defined as those with a Status of Failed and a Revision of either None or InReview.

  - To retry specified items in the queue, use the following command. The -Id parameter, which specifies item IDs, supports auto-completion:

    PS Orch1:\Shared> Redo-OrchQueueItem YourQueueName <item IDs>

  - To retry all failed items in a queue:

    PS Orch1:\Shared> Get-OrchQueueItem YourQueueName -Status Failed -Revision None,InReview | Redo-OrchQueueItem -Verbose

  - Please note that the Get-OrchQueueItem cmdlet can retrieve up to a maximum of 1000 items at a time. If there are more than 1000 retryable items, repeatedly execute following command until the -Verbose parameter no longer outputs anything:

    PS Orch1:\Shared> Get-OrchQueueItem YourQueueName -Status Failed -Revision None,InReview | Redo-OrchQueueItem -Verbose

  - To retry all retryable queue items across all queues in the tenant:

    PS Orch1:\> Get-OrchQueueItem -Recurse * -Status Failed -Revision None,InReview | Redo-OrchQueueItem

- Fixed an issue where the -UserName parameter completer for the Add-OrchPmGroupMember cmdlet was not functioning correctly.

## [0.9.8.22] - 2024-12-16
- In version 0.9.8.16, the parameter name of the Add-OrchProcess cmdlet was changed from -PackageId to -Id. However, the column name in the CSV file output by Get-OrchProcess -ExportCsv was not updated accordingly. As a result, this CSV file could not be imported using the Add-OrchProcess cmdlet.

- When the Get-OrchProcess cmdlet tried to deserialize ReleaseDto from the server, it failed if the ResourceOverwrite property had a value because its type was not documented in the Swagger doc. Based on the JSON returned by Automation Cloud, I defined the ResourceOverwrite type correctly to resolve the error. To account for other Orchestrator versions returning differently defined ResourceOverwrite, deserialization failures now set the value to null instead of throwing an exception. This may require future adjustments.

- A warning is now displayed if the required scope specifications for UiPathOrch are not listed in the configuration file.

- The authentication process can now be canceled with Ctrl+C.

## [0.9.8.21] - 2024-12-12
- The member names included in UpdateInfoDto were incorrect. As a result, information from UpdateInfo was not properly included in the output of cmdlets such as Get-OrchUserSession.

- When importing a CSV using the Add-OrchFolderUser cmdlet, if multiple roles were specified in the Roles column as comma-separated values, a warning stating "No matching role found" was incorrectly displayed, even though the processing completed successfully.

## [0.9.8.20] - 2024-12-04
- Under certain conditions, the Copy-Item cmdlet was failing. This issue has been present since UiPathOrch 0.9.8.11.

- Fixed an issue where the Add-OrchTrigger and Update-OrchTrigger cmdlets could not add multiple account-machine mappings. These mappings can be specified using the -MachineRobots parameter. The valid format for this parameter can be confirmed using auto-completion.

- The -MachineRobots parameter of the Add-OrchTrigger and Update-OrchTrigger cmdlets now supports wildcards for the internal RobotName, MachineName, and HostMachineName fields. While auto-completion is not available for these internal values, using wildcards allows you to perform the intended operation even if the exact RobotName or MachineName is unknown. For example, to add all combinations of RobotName, MachineName, and HostMachineName available in the current folder as account-machine mappings to <your triggers>, use the following command:

  PS Orch1:\Shared> Update-OrchTrigger <your trigger names> -MachineRobots '[{"RobotName":"*","MachineName":"*","HostMachineName":"*"}]'

- The completer for the -UserName parameter in the following functions stopped working in version 0.9.8.16:
  - Enable-OrchUserAttended
  - Enable-OrchPersonalWorkspace
  - Disable-OrchUserAttended
  - Disable-OrchPersonalWorkspace

  Note: Functions refer to cmdlets implemented in .ps1 files. The implementations of the above functions are located in the Functions directory under the UiPathOrch installation directory.

- Changed the output format of the Get-OrchActivitySetting cmdlet from table view to list view. Additionally, the members of SignalR are now expanded and displayed.

## [0.9.8.19] - 2024-11-30
- Added the following cmdlets:
  - Get-OrchFolderMachineAccountMapping
  - Enable-OrchFolderMachineAccountMapping
  - Disable-OrchFolderMachineAccountMapping

- Regarding the Enable and Disable cmdlets mentioned above:
  - The first positional parameter -Name specifies the machine name.
  - The second positional parameter -UserName specifies the account name.
  - These parameters support wildcards. To specify exact names, you can use auto-completion.
  - Additionally, like other cmdlets, the -WhatIf, -Verbose, and -Confirm switch parameters are supported.
  - For example, to remove all account mappings for all machines assigned to all folders, you can use the following command:
    PS Orch1:\> Disable-OrchFolderMachineAccountMapping -Recurse * *

- Added the -Scope parameter to the Add-OrchMachine cmdlet. In addition to Machine Templates, it is now possible to add Standard and Serverless machines.

- Fixed an issue where the header and values in the CSV file output by Get-OrchMachine -ExportCsv were misaligned. Additionally, the following columns are now included in the output. This CSV file can be imported using Add-OrchMachine and Update-OrchMachine cmdlets:
  - Scope
  - RobotUsers
  - UpdatePolicyType
  - UpdatePolicyVersion
  - MaintenanceCron
  - MaintenanceDuration
  - MaintenanceEnabled
  - MaintenanceTimezoneId

## [0.9.8.18] - 2024-11-27
- Added the following parameter to the Add-OrchMachine cmdlet:
  - -RobotUsers 

- Added the following parameters to the Update-OrchMachine cmdlet:
  - -RobotUsers 
  - -AutomationType
  - -TargetFramework

## [0.9.8.17] - 2024-11-26
- The Add-OrchUser cmdlet was unable to add robot accounts with the -UR_Password parameter.

- The -SourceRecurse switch parameter of the Import-OrchPackage cmdlet has been renamed to -Recurse to make it easier for users to find this parameter.

- The -WarnNoMatch parameter in the following cmdlets has been renamed to -NoMatchWarning. This change was made to reduce the risk of user errors, such as mistakenly specifying -WarnNoMatch instead of -WhatIf.
  - Remove-OrchUser
  - Remove-OrchFolderUser
  - Remove-OrchPmUser
  - Remove-OrchPmGroupMember
  - Remove-OrchPmAllocationFromPmLicensedGroup

## [0.9.8.16] - 2024-11-25
- The following cmdlets for managing users now support the -Type parameter:
  - Get-OrchUser
  - Copy-OrchUser
  - Remove-OrchUser
  - Remove-OrchRoleFromUser
  - Add-OrchRoleToFolderUser
  - Remove-OrchRoleFromFolderUser

- Fixed an issue where the completers for the Add-OrchProcess cmdlet were not functioning properly.

- Renamed the -JobId parameter in Get-OrchJob to -Id.

- Renamed the -PackageId parameter in Add-OrchProcess to -Id.

- Resolved an issue in the Add-OrchPmGroupMember cmdlet where the auto-completion for the -UserName parameter included local group names. Since local groups cannot be added to groups, local group names are no longer displayed as suggestions.

- Fixed an issue where the -UserName parameter in the Set-OrchPmRobotAccount cmdlet was unintentionally hidden.

## [0.9.8.15] - 2024-11-22
- When executing cmdlets with parameters instructing the retrieval of detailed information (e.g., Get-OrchProcess -ExpandDetails) across many folders (by specifying parameters such as -Recurse or -Path), an error stating "non-concurrent collections must have exclusive access" rarely occurred.

- When specifying the -Recurse switch parameter for any cmdlets, the output previously mixed personal workspace folders and other folders. This behavior has been corrected so that all personal workspace folders are output first, followed by other folders.

  - Please note that personal workspaces that have been started exploring via the Orchestrator web interface have been operable from earlier versions of UiPathOrch. However, since starting to explore personal workspaces is not supported via API, this operation must be performed manually through the web interface.

  - To reflect personal workspace explorations started on the web in a PowerShell session, please execute the Clear-OrchCache cmdlet to clear the folder cache.

## [0.9.8.14] - 2024-11-21
- The version number is now displayed on the screen after logging in with the browser using OAuth non-confidential settings.

## [0.9.8.13] - 2024-11-20
- The Add-OrchPmGroupMember cmdlet has been improved.
  - When the tenant is integrated with Active Directory, it is now possible to add AD groups to local groups.

  - When querying names in the directory, the queries are now performed in bulk whenever possible.

## [0.9.8.12] - 2024-11-18
- The ResumeVersion property of JobDto was incorrectly defined as a string, which caused an error when retrieving resumed jobs using the Get-OrchJob cmdlet. This has been fixed by changing the ResumeVersion property to int.

- Fixed an issue where the source property of users was not included in the output when executing Get-OrchPmGroup -ExpandMembers.

- Enhanced the processing speed of Get-OrchPmGroup -ExpandMembers.

- Added the following query parameters to the Get-OrchJob cmdlet:
  - -StartTimeAfter
  - -StartTimeBefore
  - -EndTimeAfter
  - -EndTimeBefore
  - -ResumeTimeAfter
  - -ResumeTimeBefore

- Updated the output of the Get-OrchUser cmdlet to include the following properties:
  - ExplicitMayHaveRobotSession
  - ExplicitMayHaveUserSession
  - ExplicitMayHavePersonalWorkspace
  - ExplicitRestrictToPersonalWorkspace

- Fixed an issue where the Directory of triggers did not display correctly immediately after triggers were created using the Add-OrchTrigger cmdlet.

## [0.9.8.11] - 2024-11-12
- When RedirectUrl was set at the root level of the configuration file, connections to confidential app settings could not be established.

- Previously, each entity used a distinct cache implementation, despite the code being nearly identical. To streamline maintenance, the common code has now been extracted and unified. This change improves code maintainability and slightly reduces the module's footprint. Additionally, several minor issues were fixed in the process.

- In the former implementation of Get-OrchLog, logs sorted by TimeStamp could retrieve over 10,000 rows by generating an OData query based on the TimeStamp value of the last row fetched. However, this approach sometimes caused log rows on page boundaries to be missed. Therefore, the automatic page splitting by TimeStamp values has been removed. This change is expected to improve functionality, though as a trade-off, it is no longer possible to retrieve over 10,000 log rows at once. If needed, please adjust the query parameters manually and execute the Get-OrchLog cmdlet in segments. Then, by running the Get-OrchLog cmdlet without parameters, the cached log rows can be combined and output.

- The Get-OrchQueueItem cmdlet has been enhanced.
  - In Automation Cloud, the number of queue items that can be retrieved at once is limited to 100. Previously, specifying -First 100 was required when executing the Get-OrchQueueItem cmdlet to obtain the expected results. This limitation has been removed by automatically paginating in increments of 100 rows.

  - The DateTime values returned by the Get-OrchQueueItem cmdlet (such as DueDate, DeferDate, etc.) are now output in the local time zone. Previously, the default view displayed DateTime values in the local time zone, but they appeared in UTC format when redirected via a pipeline.

  - Several query parameters (such as -DueDateAfter and -DueDateBefore) have been added.

  - The Get-OrchQueueItem cmdlet now displays a progress bar.

## [0.9.8.10] - 2024-11-07
- For cmdlets that copy folder entities (such as Copy-OrchAsset), the process has been modified so that even if reading entities from a folder fails, the operation continues with subsequent folders without interruption.

- The -Recurse switch parameter has been added to the following cmdlets, allowing -Recurse to be used with all cmdlets that copy folder entities:
  - Copy-OrchBucket
  - Copy-OrchProcess
  - Copy-OrchQueue
  - Copy-OrchTestDataQueue
  - Copy-OrchTestSet
  - Copy-OrchTestSetSchedule

- When the source and destination folders have an identical subfolder structure, specifying -Recurse on folder entity copy cmdlets will automatically copy each folder's entities to the corresponding destination folder. For example, to copy all storage buckets from one tenant to another with an identical folder structure, use the following command:
  PS Src:\> Copy-OrchBucket -Recurse * Dst:\

- For the Copy-OrchPmUser cmdlet, when the source user's email is empty, this will now set the destination user's username to the source user's username. Previously, the source user's email was always set as the destination user's username, even if it was empty.

## [0.9.8.9] - 2024-11-06
- When retrieving logs from multiple folders with the Get-OrchLog cmdlet and specifying the -First parameter, it was not handled correctly (the internal counter was not reset). As a result, logs could not be retrieved from the second folder onward.

- The -JobId parameter in the Get-OrchLog cmdlet was not functioning and has been removed.

- The Copy-OrchTrigger, Copy-OrchApiTrigger, and Copy-OrchTestSet cmdlets have been updated to change the method for searching robots in the destination tenant.  
  Previously, the following endpoint was used to search for robots in the destination tenant:
    - GET /odata/Robots/UiPath.Server.Configuration.OData.GetConfiguredRobots?$expand=User
  This has been modified to use the following endpoint for robot searches:
    - GET /odata/Robots/UiPath.Server.Configuration.OData.GetRobotsFromFolder(folderId={folderId})

## [0.9.8.8] - 2024-11-05
- The Move-OrchFolderUser cmdlet has been added. This cmdlet moves folder users within a tenant's folders.

- The Copy-OrchPmUser cmdlet has been added. This cmdlet copies organizational users between organizations. If the groups to which the users belong do not exist in the destination organization, they are automatically created.

- The parameter for cmdlets handling PmUser has been changed from -UserName to -Email. It was more appropriate to use -Email for uniquely identifying PmUser rather than -UserName. Note that the -Email parameter has an alias -UserName. The modified cmdlets are as follows:
  - Get-OrchPmUser
  - Update-OrchPmUser
  - Remove-OrchPmUser

## [0.9.8.7] - 2024-11-04
- When migrating from MSI Orchestrator to Automation Cloud, user identifiers often change from usernames to email addresses. As a result, user migration did not always function as expected. To address this, if a user is not found when searched by username in the destination tenant's directory, the directory is now also searched using the user's email address. This update ensures that the Copy-OrchUser, Copy-Item, Copy-OrchFolderUser, and Copy-OrchAsset cmdlets work as expected when migrating users from MSI Orchestrator to Automation Cloud.

- The following nodes have been added to the root of UiPathOrchConfig.json:
  - Description
  - RedirectUrl
  - HttpListener
  - Scope
  - Enabled

  The values set in these root nodes are shared across all PSDrives as child nodes. These values can be overridden (cascaded) by defining nodes with the same name within each PSDrive's node. This allows for a much more concise configuration file, especially when dealing with many tenants within the same organization. The RedirectUrl setting, in particular, can likely be shared among multiple PSDrive configurations.

- In line with the above changes, the template for UiPathOrchConfig.json has been updated.

- Values cascaded to each PSDrive can now be verified using the Get-OrchPSDrive cmdlet as follows:
  PS> Get-OrchPSDrive | select *

- The Update-OrchTrigger cmdlet has been updated so that passing an empty string to the -MachineRobots parameter now removes MachineRobots.

## [0.9.8.6] - 2024-11-03
- Added the Move-OrchPmGroupMember cmdlet. This cmdlet moves users between organizational groups within a tenant.

## [0.9.8.5] - 2024-11-01
- The Disable-OrchTrigger cmdlet had stopped working in version 0.9.7.14. This issue was introduced during the process of sharing implementation with the Enable-OrchTrigger cmdlet. We apologize for any inconvenience caused by this problem.

- These cmdlets have been renamed
  - From:
    - Add-OrchPmMemberToPmGroup
    - Remove-OrchPmMemberFromPmGroup
  - To:
    - Add-OrchPmGroupMember
    - Remove-OrchPmGroupMember 
  We apologize for any inconvenience caused by this change.

## [0.9.8.4] - 2024-10-30
- Configuration File-Related Updates:
  - The HttpListener in UiPathOrchConfig.json is now automatically configured from RedirectUrl. The value of HttpListener will be the same as RedirectUrl with a trailing slash added. This allows the configuration file to work without specifying HttpListener. However, if the port number specified in RedirectUrl is 1024 or below, you still need to include HttpListener in the configuration file as before.

  - Changed the value of RedirectUrl in the template file of UiPathOrchConfig.json to "http://localhost:8085/Temporary_Listen_Addresses" (in other words, changed the port from 80 to 8085). Also, removed HttpListener from this file. If the configuration file does not exist when Import-Module UiPathOrch is executed, a configuration file will be automatically created from this template.

- Role-Related Updates:
  - Added the -ExportCsv parameter to the Get-OrchRole cmdlet. Like other cmdlets, you can specify a folder or file path for exporting the CSV. If a folder path is specified, it will output with the default file name "ExportedRoles.csv". This CSV file can be imported using the Set-OrchRole cmdlet.

  - Added the Set-OrchRole cmdlet. If a role with the name specified by the -Name parameter (Name column in the CSV) already exists, it will be updated. If it does not exist, a new role with that name will be created.

- Other:
  - The execution result of Get-OrchRole -ExpandPermission was incorrect. I apologize for the inconvenience.

## [0.9.8.3] - 2024-10-28
- The Get-OrchPmAuditLog cmdlet has been added. Similar to Get-OrchJob and Get-OrchLog cmdlets, running it without specifying filter parameters will output the entire cache. Please note that the only filter parameters available for this cmdlet are -Skip and -First.

- The -ExportCsv parameter has been added to the Get-OrchFolderMachine cmdlet. Machines inherited from parent folders will not be included in this CSV file. This CSV file can be imported using the Add-OrchFolderMachine cmdlet. Please be aware that if you are importing it into a different tenant, you need to modify the drive name embedded in the Path column of the CSV file.

- The -PropagateToSubFolders parameter of the Add-OrchFolderMachine cmdlet was not functioning. When the parameter was added in an earlier version, the implementation was forgotten. My apologies for this oversight.

## [0.9.8.2] - 2024-10-27
- The behavior of the Get-OrchAuditLog cmdlet has been improved.  

  - This cmdlet can now call the /odata/AuditLogs/UiPath.Server.Configuration.OData.GetAuditLogDetails(auditLogId={auditLogId}) endpoint. When the -ExpandDetails switch parameter is specified, the output from this endpoint is cached in the Details member of each audit log entry. Additionally, JSON text stored in Details.CustomData is automatically expanded into Details.CustomDataExpanded.

  - When no filter parameters are specified, cached content is now output. Previously retrieved logs can be obtained quickly. However, even in this case, if the -ExpandDetails switch parameter is specified, an API call is made for log entries whose Details are not cached.

  - The Entities.CustomData returned from the API contains JSON text, which is now automatically expanded into Entities.CustomDataExpanded. This content can be easily checked by redirecting the output to the ConvertTo-Json cmdlet.  

  - The output is now sorted in descending order by ExecutionTime with odata query, making the -Skip and -First parameters easier to use.

## [0.9.8.1] - 2024-10-25
- The configuration file property name Proxy.Address has been changed to Proxy.Url for consistency. Apologies for any inconvenience.

## [0.9.8.0] - 2024-10-25
- Support for proxy connections has been added. To configure the proxy, place the following section at the beginning of the UiPathOrchConfig.json file, directly under the root (i.e., parallel to "PSDrives"). This "Proxy" section can also be defined inside each PSDrive, where it will override the root-level "Proxy" settings.

{
  "Proxy": {
    "Address": "http://proxy.example.com:8080",
    "BypassProxyOnLocal": true,
    "UseDefaultCredentials": false,
    "Credentials": {
      "Username": "PROXY_USERNAME",
      "Password": "PROXY_PASSWORD"
    },
    "Enabled": true
  },

  "PSDrives": [
    ...

- For example, to enable the proxy for all PSDrives but disable it for a specific PSDrive, you can include the following in the configuration of that PSDrive:

      "Proxy": {
        "Enabled": false
      }

## [0.9.7.18] - 2024-10-25
- The CSV import process in the Update-OrchUser cmdlet was not handled correctly.

- The -UserName parameter of the Update-OrchPmUser cmdlet did not support CSV imports.

## [0.9.7.17] - 2024-10-23
- Removed the -Email parameter from the Update-OrchPmUser cmdlet. This is because changing the email is not supported by the API, and it would not yield the expected results.

- Changed the endpoint called by the Get-OrchPmUser cmdlet for Automation Cloud:
  - Before: GET /api/User/users/{partitionGlobalId} 
  - After: GET /portal_/api/identity/UserPartition/licenses?partitionGlobalId={partitionGlobalId} 
  - When the target is MSI Orchestrator, the cmdlet will continue to call the following endpoint: GET /api/UserPartition/users/{partitionGlobalId} 

- Added the following Content-Type header to all HTTP GET requests. Generally, this header is not required when performing GET requests to Orchestrator Web API endpoints, but the endpoint called by the above Get-OrchPmUser cmdlet returned an error without it:
  Content-Type: application/json; charset=utf-8

- If the Orchestrator API version is below 16, the processing of the following cmdlets is now skipped. This change also helps prevent unnecessary errors when copying folders in older versions of Orchestrator:
  - Get-OrchApiTrigger
  - Get-OrchTestCase
  - Get-OrchTestCaseExecution
  - Get-OrchTestSet
  - Get-OrchTestSetExecution
  - Get-OrchTestDataQueue

## [0.9.7.16] - 2024-10-21
- The Update-OrchProcessVersion cmdlet now includes the -Id parameter. You can specify the target process using -Id instead of -Name. This allows the cmdlet to be executed without the need for the OR.Execution.Read scope in OAuth (however, OR.Execution.Write is still required).

- The exception handling in the Get-OrchProcess cmdlet was incomplete.

## [0.9.7.15] - 2024-10-21
- The Copy-Item and Copy-OrchFolderUser cmdlets were not copying robots and applications assigned to folders.

- The completer for the -UserName parameter in the Add-OrchFolderUser cmdlet was not functioning under certain conditions.

- After updating PmGroup and PmRobotAccount, the directory cache was not automatically cleared.

- Get-OrchUser -ExportCsv now outputs the UR_CredentialExternalName column.

- Added the -UR_CredentialExternalName parameter to the Add-OrchUser and Update-OrchUser cmdlets.

- The CSV file generated by the following command was inappropriate:
PS Orch1:\> Get-OrchRole -ExpandPermission | Export-Csv <filepath>

## [0.9.7.14] - 2024-10-17
- The Copy-OrchUser cmdlet now searches for a user with the same name as the source user in the destination tenant, and if found, sets that user's identifier.

- The Add-OrchUser cmdlet had recently stopped being able to add robots, but this has been fixed.

## [0.9.7.13] - 2024-10-15
- The Enable-OrchFolderMachineInherit and Disable-OrchFolderMachineInherit cmdlets have been added. These cmdlets replicate the functionality of the "Propagate machine to subfolders" menu in the Orchestrator web interface.

- The Copy-Item and Copy-OrchFolderMachine cmdlets now correctly copy the PropagateToSubFolders property of folder machines. Additionally, these cmdlets no longer copy folder machines where the IsAssigned property is set to False.

- There was an issue where the Copy-OrchMachine cmdlet failed to copy the Account-Machine Mappings of tenant machines under certain conditions. Additionally, if a robot with the same name is not found in the destination tenant, the copy process will now continue with a warning, whereas previously, the operation would fail.

## [0.9.7.12] - 2024-10-15
- The Get-DuRole and Get-DuUser cmdlets have been added. Please note that these cmdlets work on drives of the UiPathOrchDu provider.

- The Get-OrchPSDrive cmdlet now outputs drive information for UiPathOrchDu and UiPathOrchTm providers in addition to the UiPathOrch provider.

## [0.9.7.11] - 2024-10-11
- The Get-OrchMachineClientSecretId cmdlet has been added. By combining it with the Remove-OrchMachineClientSecret cmdlet, it is now easy to bulk delete client secrets issued before a specified date and time. Here's how:
PS Orch1:\> Get-OrchMachineClientSecretId | ? CreationTime -LT '2024/10/01' | Remove-OrchMachineClientSecret

- The Clear-OrchCache cmdlet was not clearing the cache for the Get-OrchLog cmdlet.

## [0.9.7.10] - 2024-10-10
- When outputting a CSV file using -ExportCsv, if -CsvEncoding is specified as UTF, a BOM (Byte Order Mark) is now added to the beginning of the file. This ensures that the CSV file can be opened in Excel without garbled characters in a Japanese environment, even if -CsvEncoding sjis is not specified.

- The Add-OrchMachineSecretKey cmdlet has been renamed to Add-OrchMachineClientSecret.

- The Remove-OrchMachineClientSecret cmdlet has been added.

- The Add-OrchUser and Copy-OrchUser cmdlets now output a warning when no matching roles are found in the destination tenant.

- When copying users with the Copy-OrchUser cmdlet, if the original user has folder roles assigned, those roles are now excluded before copying.

- The Add-OrchUser and Add-OrchFolderUser cmdlets could not add users if their UserName contained characters such as + or _.

- The Copy-OrchTrigger cmdlet now continues copying even if a robot with the same name is not found in the destination tenant, after outputting an error. Previously, the copy would fail if a robot with the same name was not found.

## [0.9.7.9] - 2024-10-07
- The Add-OrchMachineSecretKey cmdlet has been added.

- The Add-OrchFolderUser cmdlet now outputs a warning when no roles matching the wildcard specified in -Roles are found.

- The Copy-OrchRole cmdlet did not copy roles where IsStatic was set to True.

- In recent versions, some cmdlets that manage tenant users had stopped working under certain conditions.

- The Get-OrchUser cmdlet now includes the -ExportCsv parameter. It should export all parameters, including the Execution Settings of Unattended Robots. This CSV file can be imported using the Add-OrchUser and Update-OrchUser cmdlets.

- The Add-OrchUser and Update-OrchUser cmdlets now have many additional parameters. You should now be able to specify all the parameters that can be set through the web interface, including the Execution Settings of Unattended Robots.

- The processing speed of the Get-OrchUser cmdlet has been improved when the -ExpandDetail or -ExportCsv switch parameters are specified. Additionally, a progress bar is now displayed.

- The date and time data included in the entities output by the Get-OrchJob, Get-OrchLog, and Get-OrchAuditLog cmdlets are now output in the local timezone. Previously, they were displayed in the local timezone only when output to the console using the default view, but were output in UTC when piped to other cmdlets.

## [0.9.7.8] - 2024-09-30
- The name of the Add-OrchPmLicenseToPmLicensedGroup cmdlet has been changed to Add-OrchPmLicenseToPmGroup.

- The completer for the Add-OrchPmLicenseToPmGroup cmdlet was not functioning as expected. Additionally, it was not possible to assign licenses to groups that had not yet been assigned any licenses.

- The Remove-OrchPmLicensedGroup cmdlet has been added.

## [0.9.7.7] - 2024-09-29
- Updated the progress bars in the Copy-OrchLibrary and Copy-OrchPackage cmdlets to display overall progress.
- Added the -ProcessType filter parameter to the Get-OrchJob cmdlet.
- Removed the Get-OrchJobVideo cmdlet and replaced it with a function of the same name. The new function achieves the same functionality by calling the Get-OrchJob cmdlet, reducing code duplication and minimizing the module's footprint.

## [0.9.7.6] - 2024-09-28
- The Copy-OrchMachine cmdlet now outputs the LicenseKey and ClientSecret of the machine created in the destination tenant.

## [0.9.7.5] - 2024-09-27
- Added the -Recurse parameter to Copy-OrchPackage. When the feed folders have the same name in both the source and destination tenants, the following command will copy all packages from both the tenant feed and folder feeds. The first asterisk represents the package name, and the second asterisk represents the version number:
PS Src:\> Copy-OrchPackage * * Dst:\ -Recurse

- The Get-OrchProcess cmdlet was not retrieving retention info.

- The Import-OrchPackage cmdlet did not support CSV import.

- In addition to update-related cmdlets, the Get-OrchJob and Get-OrchLog cmdlets now also accept parameters from CSV imports. By specifying the -Path parameter via CSV, you can limit the target folders for processing. Going forward, I plan to modify other Get cmdlets to also accept parameters from CSV imports.

## [0.9.7.4] - 2024-09-24
- Bucket operations enhancements:
  - Added the -ExportCsv parameter to the Get-OrchBucket cmdlet.
  - Added the Add-OrchBucket cmdlet, which allows importing CSV files generated by the Get-OrchBucket cmdlet.

- Machine operations enhancements:
  - The Get-OrchMachine cmdlet now exports Tags along with other machine information.
  - Added the -Tags parameter to the Add-OrchMachine cmdlet for tags assignment during machine creation.

- Process operations enhancements:
  - Added the -ExpandDetails switch parameter in the Get-OrchProcess cmdlet for detailed information retrieval.
  - Fixed an issue where the Get-OrchProcess cmdlet previously output incomplete information when exporting to a CSV file.

- Format Change for the -Tags Parameter:
  The format of the -Tags parameter has changed from JSON format to simple comma-separated text in the following cmdlets:
  - Get-OrchBucket / Add-OrchBucket
  - Get-OrchProcess / Add-OrchProcess
  - Get-OrchQueue / Add-OrchQueue

## [0.9.7.3] - 2024-09-21
- Added the Get-OrchPmLicensedUser cmdlet.

- Added the -ExcludeEntities switch parameter to the Copy-Item cmdlet. When specified, only folders are copied, and folder entities (such as processes, assets, triggers, etc.) contained within them are not copied.

- When copying the root folder using Copy-Item with the -Recurse parameter, the sorting order of the folders at the destination became incorrect.

- The output of the Get-OrchJob cmdlet was incomplete.

- The Path property in the output of the Copy-OrchPmRobotAccount cmdlet was not set correctly.

## [0.9.7.2] - 2024-09-18
- Added the Update-OrchMachine cmdlet.

## [0.9.7.1] - 2024-09-17
- The Remove-OrchRoleFromUser cmdlet had stopped working in the recent version.

- Part of the output of the Get-OrchLicenseStats cmdlet was incorrect.

## [0.9.7.0] - 2024-09-16
- Renamed the following cmdlets from:
  - Get-OrchPmUserLicenseGroup
  - Remove-OrchPmAllocationFromPmUserLicenseGroup
to:
  - Get-OrchPmLicensedGroup
  - Remove-OrchPmAllocationFromPmLicensedGroup

- Added the following cmdlets:
  - Update-OrchPmUser
  - Add-OrchPmLicenseToPmLicensedGroup
  - Remove-OrchPmLicenseFromPmLicensedGroup

- Improvements:
  - Refactored the implementation of the Add-OrchPmMemberToPmGroup cmdlet.
  - Refactored the implementation of the Remove-OrchPmMemberFromPmGroup cmdlet and made the -Type parameter mandatory.

- Note on Get-OrchPmUser cmdlet:
  - For MSI Orchestrator, the Get-OrchPmUser cmdlet now calls the following endpoint (please note that this endpoint is deprecated):
  GET /api/UserPartition/users/{partitionGlobalId}
  - For Cloud Orchestrator, it continues to call the same endpoint as before:
  GET /api/User/users/{partitionGlobalId}

## [0.9.6.23] - 2024-09-11
- The Get-OrchLog cmdlet was unable to properly handle more than 10,000 log entries when the -OrderBy parameter was specified.

- When the -ExportCsv parameter was specified for the Get-OrchPmGroup cmdlet, the column name in the output .csv file was incorrect.

## [0.9.6.22] - 2024-09-09
- Like with other cmdlets, item names in the output of the Get-Item and Get-ChildItem cmdlets can now be displayed using auto-completion.

  ```powershell
  PS Orch1:\> dir | select FullName,FeedType,[press ctrl+space]
  ```

  Note: dir is an alias for Get-ChildItem, and select is an alias for Select-Object.

- In the UiPathOrchDu and UiPathOrchTm providers, the FullName property has been added to DuProject and TmProject. By specifying this in the -Path parameter, you can easily write PowerShell scripts to perform actions on all projects.

  ```powershell
  dir Orch1Du:\ | % {
      # $_ contains the project entity
      $doctype = Get-DuDocumentType -Path $_.FullName

      # Additional complex processing...
  }
  ```

  Note: % is an alias for ForEach-Object cmdlet.

- The Find-OrchFolderNoUserAssigned.ps1 script, which was located in the Examples folder, has been promoted to a function. This function lists all folders that have no users assigned to them. To output the paths of the relevant folders concisely, use the following command:

  ```powershell
  PS> Find-OrchFolderNoUserAssigned Orch1:\ -IncludeInherited | select -ExpandProperty FullName
  ```

- The following cmdlets previously failed when a package with the same name already existed in the destination. They have been modified to skip the API call when a package with the same name is found. This significantly improves processing speed when many packages with the same name already exist:
  - Copy-OrchLibrary
  - Copy-OrchPackage
  - Import-OrchLibrary
  - Import-OrchPackage

- The -ExpandDetails switch parameter has been added to the Get-OrchTrigger cmdlet. This instructs it to call GET /odata/ProcessSchedules({processScheduleId}).

## [0.9.6.21] - 2024-09-08
- The Get-OrchJob, Get-OrchLog, and Get-OrchQueueItem cmdlets now support specifying sorting fields and sorting order. You can specify these using the -OrderBy and -OrderAscending parameters.

- Some parts of the output of the Get-OrchQueueItem cmdlet were not being processed correctly.

## [0.9.6.20] - 2024-09-07
- Added the -ExpandDetails switch parameter to the Get-OrchUser cmdlet. This allows retrieving detailed user information, such as the UpdatePolicy property.

- Copy-OrchUser was not properly copying certain properties, such as the UpdatePolicy property.

- Added the Update-OrchUser cmdlet, which allows updating any user information. For example, to enable attended automation for a user, use the following command:
  PS> Update-OrchUser <username> -MayHaveRobotSession True

- To enable unattended automation for a user, use the following command:
  PS> Update-OrchUser <username> -MayHaveUnattendedSession True -UR_UserName <windows domain\user> -UR_Password <windows password>

- When executing the Enable-OrchUserAttended and Disable-OrchUserAttended cmdlets, some user properties (such as the UpdatePolicy property) were being lost.

- Deprecated the Enable-OrchUserAttended and Disable-OrchUserAttended cmdlets and replaced them with functions of the same names. These functions achieve the same functionality by calling the Update-OrchUser cmdlet, which reduces code duplication and minimizes the module's footprint.

- Similarly, added the Enable-OrchPersonalWorkspace and Disable-OrchPersonalWorkspace functions for enabling or disabling a user's personal workspace. These functions also call the Update-OrchUser cmdlet to achieve their functionality.

- The Remove-OrchPersonalWorkspace cmdlet now automatically disables the target personal workspace folder before removing it. This fix prevents the personal workspace from being recreated immediately after removal.

- When removing a personal workspace using Remove-Item, the target personal workspace folder is now automatically disabled before removal, just as with Remove-OrchPersonalWorkspace.

## [0.9.6.19] - 2024-09-06
- The Copy-OrchFolderUser cmdlet was unable to process directory users.

## [0.9.6.18] - 2024-09-06
- The endpoint called by the Get-OrchPmUser cmdlet has been changed from GET /api/UserPartition/users/{partitionGlobalId} to GET /api/User/users/{partitionGlobalId}.
- The Add-OrchPmUserBulk cmdlet has been added. This cmdlet wraps the Platform Management API endpoint POST /api/User/BulkCreate. It supports importing CSV files to create users in bulk. If there are rows in the CSV that can be aggregated, they will be processed in a single API call.
- The format of the CSV that can be imported is as follows. The only required parameter is Email:
  Path,Email,Name,SurName,DisplayName,Type,BypassBasicAuthRestriction,InvitationAccepted,GroupName
- To specify multiple group names in the GroupName field of a CSV file, enclose the comma-separated group names in double quotes. If you edit the GroupName field in Excel, Excel will automatically add the double quotes.
- For Type, please specify one of the following options. This list can also be viewed using auto-completion on the command line:
  user, robot, directoryUser, directoryGroup, robotAccount, application

## [0.9.6.17] - 2024-09-04
- There was an issue with the cache in the Get-OrchLog cmdlet, where the same log entry was being cached multiple times. Now, log entries that have already been added to the cache are no longer added again.

## [0.9.6.16] - 2024-09-04
- Added the FullName attribute to folder entities retrieved by the dir command. This makes it easier to write scripts that enumerate folders and execute cmdlets by specifying the FullName in the -Path parameter.
- The following script lists all folders in the specified tenant where no users are assigned:

dir Orch1:\ -Recurse | ForEach-Object {
    if (-not (Get-OrchFolderUser -Path $_.FullName)) {
        $_.FullName
    }
}

- The script Find-FoldersNoUserAssigned.ps1 has been added to the Examples folder.

## [0.9.6.15] - 2024-09-03
- When executing the Get-OrchLog cmdlet, an error occurred due to API limitations if the filter specified by the parameters matched more than 10,000 log entries. To address this, the API calls are now automatically divided to retrieve more than 10,000 log entries.
- Please note that the Get-OrchLog cmdlet caches the retrieved log entries. When executed without specifying filter parameters, it will output all cached log entries. This helps avoid repeatedly querying Orchestrator with the same filter, thereby reducing API usage and minimizing the load on Orchestrator.
- To avoid exceeding API rate limits, the Add-OrchFolderUser cmdlet now waits 600 milliseconds between API calls.

## [0.9.6.14] - 2024-09-02
- It is now possible to connect to an Orchestrator built on Azure App Service. Since the Identity Server URL will be different in this case, please specify it in the IdentityUrl key within the UiPathOrchConfig.json. For the other keys in the JSON file, use the same settings as for OAuth confidential or non-confidential configurations.
- The Get-OrchLog cmdlet now displays a progress bar.

## [0.9.6.13] - 2024-09-01
- The processing order of folders when the -Recurse switch parameter was specified was unnatural. It has been changed to process in a more natural order.
- Added the Remove-OrchCalendarDate cmdlet.
- Added the -WarnOnNoMatch switch parameter to the following cmdlets. This will output a warning if the specified user is not found:
  - Remove-OrchFolderUser
  - Remove-OrchPmUser
  - Remove-OrchPmAllocationFromPmUserLicenseGroup
- Removed the -WarnOnNoMatch switch parameter from the following cmdlets. Since these cmdlets do not support wildcards for usernames, it is more natural to output a warning by default if the specified user is not found:
  - Add-OrchFolderUser
  - Add-OrchPmMemberToPmGroup

## [0.9.6.12] - 2024-08-30
- When executing Import-Csv | Add-OrchUser, if the same user appears multiple times in the .csv file, those entries are now consolidated and processed with a single API call to add the user.
- The following cmdlets have had the -Roles parameter given an alias -TenantRoles:
  - Add-OrchUser
  - Remove-RoleFromUser
- The following cmdlets have had the -Roles parameter given an alias -FolderRoles:
  - Add-OrchFolderUser
  - Add-OrchRoleToFolderUser
  - RemoveRoleFromFolderUser
- These new aliases for the parameters allow you to consolidate your .csv files for user management.

## [0.9.6.11] - 2024-08-27
- Some parameter names in the Get-OrchJob and Get-OrchLog cmdlets were incorrect.
- When executing the Get-OrchLog cmdlet without specifying any filter parameters, the contents of the cache are now output.
- The Get-OrchJob cmdlet now displays a progress bar.

## [0.9.6.10] - 2024-08-25
- The Copy-OrchCalendar cmdlet stopped working in version 0.9.6.9. We sincerely apologize for this issue.

## [0.9.6.9] - 2024-08-25
- Added the Add-OrchCalendarDate cmdlet. You can specify multiple calendars using wildcards and commas. If a non-existent calendar name is specified, a new calendar will be created with that name. Multiple dates can be added at once. You can also import dates from a CSV file. To add dates up to yesterday, specify the -AllowPastDates switch parameter.
- Added the -ExportCsv parameter to the Get-OrchCalendar cmdlet. This CSV can be imported using the Add-OrchCalendarDate cmdlet.
- Renamed the Id parameter in the Get-OrchLog cmdlet to -JobId and made this parameter non-mandatory. Additionally, added the -Recurse parameter and several filter parameters. These changes make the cmdlet easier to use.
- Modified the Get-OrchJob and Get-OrchQueueItem cmdlets to process in a single thread to avoid API rate limits, with a 600-millisecond wait between each API call.
- Fixed an issue where the Add-OrchPmMemberToPmGroup cmdlet did not work under certain conditions.
- Updated Set-OrchAsset to prevent the creation of new assets with names containing wildcard characters. If you want to create an asset with a name containing wildcards, escape the name with a backtick.
- Added the -WarnOnNoMatch switch parameter to the following cmdlets. It outputs a warning if the specified user does not exist:
  - Add-OrchUser
  - Remove-OrchUser
  - Add-OrchPmMemberToPmGroup
  - Remove-OrchPmMemberFromPmGroup

## [0.9.6.8] - 2024-08-21
- The Get-OrchPmGroup cmdlet stopped working in version 0.9.6.7. We sincerely apologize for this issue.
- The -ExpandGroup parameter of the Get-OrchPmRobotAccount cmdlet was not functioning correctly.
- Cmdlets that accept the -ExportCsv parameter now escape Path and Name of entities containing wildcard characters when exporting to CSV.

## [0.9.6.7] - 2024-08-19


## [0.9.6.6] - 2024-08-18


## [0.9.6.5] - 2024-08-17


## [0.9.6.4] - 2024-08-16


## [0.9.6.3] - 2024-08-16


## [0.9.6.2] - 2024-08-13


## [0.9.6.1] - 2024-08-08


## [0.9.6.0] - 2024-08-07


## [0.9.5.16] - 2024-08-06


## [0.9.5.15] - 2024-08-06


## [0.9.5.14] - 2024-08-05


## [0.9.5.13] - 2024-08-04


## [0.9.5.12] - 2024-08-01


## [0.9.5.11] - 2024-07-31


## [0.9.5.10] - 2024-07-26


## [0.9.5.9] - 2024-07-25


## [0.9.5.8] - 2024-07-25


## [0.9.5.7] - 2024-07-25


## [0.9.5.6] - 2024-07-21


## [0.9.5.5] - 2024-07-18


## [0.9.5.4] - 2024-07-17


## [0.9.5.3] - 2024-07-11


## [0.9.5.2] - 2024-07-10


## [0.9.5.1] - 2024-07-09


## [0.9.5.0] - 2024-07-06


## [0.9.4.0] - 2024-06-30


## [0.9.3.1] - 2024-06-28


## [0.9.3.0] - 2024-06-26


## [0.9.2.2] - 2024-06-24


## [0.9.2.1] - 2024-06-23


## [0.9.2.0] - 2024-06-20


## [0.9.1.1] - 2024-06-19


## [0.9.1.0] - 2024-06-16


## [0.9.0.1] - 2024-06-13


## [0.9.0.0] - 2024-06-04


## [0.8.11.1] - 2024-05-27


## [0.8.11.0] - 2024-05-26


## [0.8.10.13] - 2024-05-24


## [0.8.10.12] - 2024-05-23


## [0.8.10.11] - 2024-05-21


## [0.8.10.10] - 2024-05-19


## [0.8.10.9] - 2024-05-13


## [0.8.10.8] - 2024-05-10


## [0.8.10.7] - 2024-05-09


## [0.8.10.6] - 2024-05-07


## [0.8.10.5] - 2024-05-06


## [0.8.10.4] - 2024-05-06


## [0.8.10.3] - 2024-05-05


## [0.8.10.2] - 2024-05-03


## [0.8.10.1] - 2024-05-02


## [0.8.10.0] - 2024-04-30


## [0.8.9.8] - 2024-04-19


## [0.8.9.7] - 2024-04-18


## [0.8.9.6] - 2024-04-16


## [0.8.9.5] - 2024-04-15


## [0.8.9.4] - 2024-04-15


## [0.8.9.3] - 2024-04-13


## [0.8.9.2] - 2024-04-12


## [0.8.9.1] - 2024-04-09


## [0.8.9.0] - 2024-04-07


## [0.8.8.3] - 2024-04-02


## [0.8.8.2] - 2024-04-02


## [0.8.8.1] - 2024-04-02


## [0.8.8.0] - 2024-03-29


## [0.8.7.5] - 2024-03-28


## [0.8.7.4] - 2024-03-27


## [0.8.7.3] - 2024-03-24


## [0.8.7.2] - 2024-03-23


## [0.8.7.1] - 2024-03-20


## [0.8.7.0] - 2024-03-18


## [0.8.6.8] - 2024-03-15


## [0.8.6.7] - 2024-03-13


## [0.8.6.6] - 2024-03-12


## [0.8.6.5] - 2024-03-12


## [0.8.6.4] - 2024-03-11


## [0.8.6.3] - 2024-03-10


## [0.8.6.2] - 2024-03-08


## [0.8.6.1] - 2024-03-08


## [0.8.6.0] - 2024-03-04


## [0.8.5.5] - 2024-03-01


## [0.8.5.4] - 2024-02-27


## [0.8.5.3] - 2024-02-27


## [0.8.5.2] - 2024-02-27


## [0.8.5.1] - 2024-02-26


## [0.8.5.0] - 2024-02-25


## [0.8.4.0] - 2024-02-23


## [0.8.3.7] - 2024-02-19


## [0.8.3.6] - 2024-02-18


## [0.8.3.5] - 2024-02-16


## [0.8.3.4] - 2024-02-16


## [0.8.3.3] - 2024-02-15


## [0.8.3.2] - 2024-02-12


## [0.8.3.1] - 2024-02-12


## [0.8.3.0] - 2024-02-11


## [0.8.2.0] - 2024-02-03


## [0.8.1.5] - 2024-01-31


## [0.8.1.4] - 2024-01-31


## [0.8.1.3] - 2024-01-26


## [0.8.1.2] - 2024-01-24


## [0.8.1.1] - 2024-01-17


## [0.8.1.0] - 2024-01-15


## [0.8.0.10] - 2023-12-19


## [0.8.0.9] - 2023-11-16


## [0.8.0.8] - 2023-11-13


## [0.8.0.7] - 2023-11-12


## [0.8.0.6] - 2023-11-06


## [0.8.0.5] - 2023-11-06


## [0.8.0.4] - 2023-11-06


## [0.8.0.3] - 2023-11-05


## [0.8.0.2] - 2023-11-03


## [0.8.0.1] - 2023-11-03


## [0.8.0.0] - 2023-11-03


