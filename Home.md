This wiki has been (re)enabled on 27th June 2023.

Feel free to use it as a place to put Redash related info, development tips and notes, and in-progress documentation as needed.

We'll likely migrate more user-facing info to the [Redash knowledge base](https://redash.io/help/) over time, but this wiki should be good enough for notes and similar as-is. :smile:

---

### For everyone

* [Release notes](https://github.com/getredash/redash/wiki/Release-Notes) - Releases notes for each of the monthly snapshots

### For users

* [Installing the Redash preview version](https://github.com/getredash/redash/wiki/Using-Redash-%60preview%60) - How to install the `preview` version of Redash
* [How to add the first user without using the web interface](https://github.com/getredash/redash/wiki/How-to-add-the-first-user-(Admin)-to-Redash-without-using-the-web-interface) - Useful if you want to create the first user directly using SQL

### For developers

* [Local development setup - macOS](https://github.com/getredash/redash/wiki/Local-development-setup-%E2%80%90-macOS-Sonoma-(14.6)) - How to set up macOS for developing Redash
* [Local development setup - Debian 12](https://github.com/getredash/redash/wiki/Local-development-setup-%E2%80%90-Debian-12) - How to set up a Debian 12 desktop for developing Redash
* [Local development setup - Ubuntu](https://github.com/getredash/redash/wiki/Local-development-setup) - How to set up an Ubuntu 20.04 desktop, for Redash development purposes
* [Testing your changes](https://github.com/getredash/redash/wiki/Testing-your-changes) - Follows on from the local dev setup page, explaining how the Redash tests work and how to run them
* [The list of our Redash "make" commands](https://github.com/getredash/redash/wiki/The-list-of-Redash-make-commands) - These are used to drive the Redash build and and test processes

#### Redash database structure

As of commit [2ab07f9fc32f574894b59de56a462e9c39833f99](https://github.com/getredash/redash/commit/2ab07f9fc32f574894b59de56a462e9c39833f99) on 7th September 2024.

* [Overall database structure](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-overall_structure)
* [access_permissions table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-access_permissions-table)
* [alembic_version table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-alembic_version-table)
* [alert_subscriptions table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-alert_subscriptions-table)
* [alerts table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-alerts-table)
* [api_keys table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-api_keys-table)
* [changes table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-changes-table)
* [dashboards table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-dashboards-table)
* [data_source_groups table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-data_source_groups-table)
* [data_sources table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-data_sources-table)
* [events table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-events-table)
* [favorites table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-favorites-table)
* [groups table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-groups-table)
* [notification_destinations table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-notification_destinations-table)
* [organizations table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-organizations-table)
* [queries table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-queries-table)
* [query_results table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-query_results-table)
* [query_snippets table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-query_snippets-table)
* [users table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-users-table)
* [visualizations table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-visualizations-table)
* [widgets table](https://github.com/getredash/redash/wiki/Redash-database-structure-‐-widgets-table)

### For Redash Project Admins

* [Checklist to follow when creating new Redash releases](https://github.com/getredash/redash/wiki/New-version-release-checklist)

### Other

* [Wiki History](https://github.com/getredash/redash/wiki/_history) - See change history for the full wiki