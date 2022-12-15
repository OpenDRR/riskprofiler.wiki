# Welcome to the RiskProfiler wiki!

## RiskProfiler Website Maintenance HOWTO

### Synchronization with HabitatSeven codebase

* HabitatSeven’s "framework" → OpenDRR/h7-framework (automatically synchronized by fast-forwarding)
    * Almost never fails; check at <https://github.com/OpenDRR/h7-framework/actions>
* HabitatSeven’s "riskprofiler" → OpenDRR/h7-riskprofiler (automatically synchronized by cherry-picking)
    * Auto-sync may fail due to merge conflicts, e.g. when HabitatSeven updates `.gitignore` which we NRCan also modified.  (Instructions: TODO)
    * Check at <https://github.com/OpenDRR/h7-riskprofiler/actions>

### Testing and Deployment

See also [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website).
(Sorry, still in draft, to be updated, not yet public as of December 2022.)

## Data Sources

* [Dataset Access](https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets)
* [Layer Descriptions](https://github.com/OpenDRR/riskprofiler/wiki/Layer-Guide)

## Meeting Minutes

* [UX Design Internal - July 6, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-July-6,-2021)
* [UX Design Internal - June 1, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-June-1,-2021)
* [UX Design Internal - February 18, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-February-18,-2021)
* [UX Design Internal - February 11, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-February-11,-2021)
* [UX Design Internal - February 4, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-February-4,-2021)
* [UX Design Internal - January 28, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-January-28,-2021)
* [UX Design Internal - January 21, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-January-21,-2021)
* [UX Design Internal - January 14, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-January-14,-2021)
* [UX Design Internal - January 7, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-January-7,-2021)
* [UX Design Internal - December 17, 2020](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-December-17,-2020)
* [UX Design Internal - December 10, 2020](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-December-10,-2020)
* [UX Design Internal - December 3, 2020](https://github.com/OpenDRR/riskprofiler/wiki/Design-Meeting-Internal-December-3,-2020)
* [UX Design Internal - November 26, 2020](https://github.com/OpenDRR/riskprofiler/wiki/UX-Design-Internal---November-26,-2020)
* [RiskProfiler Planning Session with HabitatSeven - November 4, 2020](https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Planning-Session-with-HabitatSeven---November-4,-2020)

---

## riskprofiler-cms: Initial Design Notes from May 2021

Tasks:

* create our own docker image on docker hub
  * has the plugins (e.g. static site export)
* test manual site and static HTML export
* test build process with site export file (i.e. import the site automagically)
* test on GitHub pages
* look at automating the import/export processes

Questions: 

* is the personal WordPress more convenient than a shared install in the DEV/STAGE environment
* WordPress's built-in export/import, or 3rd-party plugins like [UpdraftPlus](https://en-ca.wordpress.org/plugins/updraftplus/) or others?
    * Example: [7 Best WordPress Backup Plugins Compared (Pros and Cons)](https://www.wpbeginner.com/plugins/7-best-wordpress-backup-plugins-compared-pros-and-cons/) (and many other similar lists out there.)

Design diagram:

* Direct view: https://app.diagrams.net/?src=about#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FOpenDRR%2Friskprofiler-cms%2Fmain%2Fdocs%2Friskprofiler-cms.drawio

Notes to self:

* `docker compose up`
* `docker compose up wpcli` for quickly test after changing the `wpcli` service settings
* `docker compose down -v`
* Work being done in the experimental `automation-wip` branch

Target finish date: June 3, 2021 (Sprint 35)
