<h1 align="center">Lansweeper Pro - Network Asset Inventory and License Tracking on Windows 10/11</h1>

<p align="center"><i>Lansweeper Pro is a network asset inventory platform that discovers hardware and software across a Windows network and keeps it organized in one console. IT administrators and managed service providers use it to see what is actually installed, keep license counts honest, and produce lifecycle reports without walking desk to desk.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0a65c2?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Lansweeper Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://farai-works2001.github.io/lansweeper-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Lansweeper Pro

Lansweeper Pro is a network asset inventory platform from Lansweeper, a Belgian software company that has specialized in IT discovery since its founding. Unlike general-purpose monitoring suites that bolted on inventory as an afterthought, it was built from the ground up around scanning networks and building a durable record of every machine, its hardware, and its installed software. Windows administrators deploy it as an agentless scanner on a central server, so no software has to be pushed onto every endpoint.

On a typical Windows network the program keeps an inventory database of desktops, laptops, and servers, pulled in by scheduled scans and optional local agents. It reads hardware details, operating system versions, patch levels, and installed applications, and it reconciles what it finds against software license entitlements. Because it stores that information in its own database, it sits alongside ticketing systems, patch management tools, and reporting stacks rather than replacing them.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 or Windows 11 (server component on Windows Server 2016 or later) | Windows Server 2022 or Windows 11 23H2 |
| CPU | 2 cores | 4 or more cores |
| RAM | 8 GB | 16 GB or more |
| Network | Wired LAN with access to scanned subnets | Dedicated gigabit or faster switch with VLAN coverage |
| Storage | 50 GB free disk space | 200 GB or more SSD storage for scan data and reports |
| Scanning scope | 1 scanning server, up to a few thousand assets | Multiple scanning servers for distributed or large networks |

## What It Does

* Discovers every reachable Windows machine on specified subnets and records its hardware configuration, including CPU, memory, disks, and BIOS details.
* Inventories installed software across discovered assets, including versions and installation paths.
* Reconciles detected installations against purchased license entitlements and flags over-deployment.
* Schedules automated network scans so the inventory stays current without manual refresh.
* Tracks asset lifecycle milestones such as purchase date, warranty status, and end-of-life dates.
* Generates reports that show software usage, license compliance, and asset age for a chosen group or site.
* Maps which assets sit on which subnets and organizes them into groups for easier management.

## Why It's Useful

The moment a Windows environment grows past a few dozen machines, keeping an accurate inventory by hand stops working. People reinstall software, swap drives, and change machines, and the spreadsheet that was accurate last year is now fiction. Lansweeper Pro scans the network on a schedule and keeps a record that reflects what is actually out there, so an administrator can answer "which machines still run this old version?" without sending out a survey.

License compliance is the other problem it takes off the table. Most organizations have some software they are paying for and some they are not, and a licensing audit can turn into a scramble. Having a live count of installations tied to entitlements makes renewal conversations, vendor audits, and budget planning much less painful. Reports that could take a week of manual tallying become something you run before a meeting.

Lifecycle reporting matters just as much day to day. Knowing which laptops are out of warranty or which servers are approaching end of support helps a team plan refreshes and budget replacements instead of reacting to failures. For managed service providers, that same reporting is a natural deliverable to hand to clients, which is why the tool sees steady use in MSP environments as well as in-house IT departments.

## Getting Started

1. Download the installer from the official Lansweeper site and run it on a Windows Server 2016 or later machine that will act as the scanning server.
2. Open the Lansweeper web console from a browser and log in with the credentials created during installation.
3. Go to the configuration page and add the subnets you want to scan, along with the Windows credentials used to read asset data.
4. Run a first manual scan from the scanning menu and let it complete so the database has baseline data.
5. Open the inventory view afterward, confirm that a known machine appears with its hardware and software details, and then enable scheduled scans.

## Common Tasks

**Audit software installations.** From the software inventory view, filter by application name and version to see every machine that has it installed. Export the filtered list to CSV for a vendor audit or a renewal discussion.

**Find machines running an outdated OS.** Use the asset report filtered by operating system version to list machines that have not been upgraded. This is the quickest way to spot stragglers before a compliance deadline.

**Check warranty coverage.** Open the asset lifecycle report, sort by warranty end date, and pull the assets expiring in the next quarter. That list feeds directly into hardware refresh planning.

**Prepare a client report.** Group assets by site or client, then generate the license compliance report for that group. The output is ready to attach to a service review without extra formatting.

## FAQ

### Does Lansweeper Pro require an agent on every machine?
No. The core discovery uses agentless scanning over the network with Windows credentials, though an optional agent is available for machines that cannot be reached by scanning.

### Can it scan non-Windows devices?
Yes. While this page focuses on Windows 10/11 and Windows Server, the scanner can also identify network devices, printers, and other assets on the subnets you configure.

### How often should scheduled scans run?
Most environments run a full scan once a day and a lighter scan more frequently, depending on network size. Start with a daily scan and adjust based on how quickly assets change.

### Where does the inventory data live?
It is stored in a database on or beside the scanning server, and access is through the web console. Backup the database alongside your other server backups.

## Notes

Lansweeper and Lansweeper Pro are trademarks of Lansweeper NV. Windows is a trademark of Microsoft Corporation. This page is informational and describes the product as of its current release.