Basic Usage
===

<!-- MarkdownTOC -->

1. [Overview](#overview)
2. [Dataset information setup](#dataset-information-setup)
    1. [Example:](#example)
3. [Repository name consistency check](#repository-name-consistency-check)
4. [Manual calculation of stats for a month](#manual-calculation-of-stats-for-a-month)
    1. [Examples for April 2016 usage](#examples-for-april-2016-usage)
        1. [Default usage: No override, no testing, no GitHub processing](#default-usage-no-override-no-testing-no-github-process)
        2. [Overriding an existing period](#overriding-an-existing-period)
        3. [Storing on GitHub and sending notification issue](#storing-on-github-and-sending-notification-issue)
        4. [Using a custom table](#using-a-custom-table)
2. [Restart after failure](#restart-after-failure)
    3. [Scenario 1, failed in the middle of storing issues on GitHub](#scenario-1-failed-in-the-middle-of-storing-issues-on-github)

<!-- /MarkdownTOC -->

<a name="overview"></a>
## Overview

Base URL: `http://<version>.tools-usagestats.vertnet-portal.appspot.com/`

Currently available versions:

* `prod`
* `dev`

How to build URLs properly:

    <Base URL>/<family>/<command>

<a name="dataset-information-setup"></a>
## Dataset information setup

Needed to ensure consistency and proper functioning. The process of extracting the reports relies on having information of all datasets already in the datastore.

Family: `admin/setup`

Command: `datasets`

Method: `POST`

Parameters (**bold** means mandatory): None

<a name="example"></a>
### Example:

```sh
curl -i -X POST -d "" http://tools-usagestats.vertnet-portal.appspot.com/admin/setup/datasets
```

<a name="repository-name-consistency-check"></a>
## Repository name consistency check

Needed to ensure consistency and proper functioning. Resource repositories on GitHub must be properly and uniquely referenced in the Carto registry table (resource_staging). Otherwise, the application won't be able to adequately store the report or send a notification issue.

Family: `admin/tools`

Command: `repo_checker`

Method: `GET` or `POST`

Parameters (**bold** means mandatory): None

Example:

```sh
curl -i -X GET http://tools-usagestats.vertnet-portal.appspot.com/admin/tools/repo_checker
```

Result: If successful, a JSON-like message; `{"result": "success"}`. Otherwise, a list of all the mismatching repository/resource names

<a name="manual-calculation-of-stats-for-a-month"></a>
## Manual calculation of stats for a month

Family: `admin/parser`

Command: `init`

Method: `POST`

Parameters (**bold** means mandatory):

- **`period`**: YYYYMM of the period to process (*i.e.*, the month for which we want to calculate usage stats). For example, 201603 for March 2016 usage stats.
- `force`: true/false, whether to override existing data for the given period. Default is `false`.
- `testing`: true/false, whether to use the testing repository (`VertNet/statReports`) instead of those for the data publishers to store reports and send issues. Default is `false`.
- `github_store`: true/false, whether to store a txt version of the reports on GitHub. Default is `false`.
- `github_issue`: true/false, whether to create a GitHub issue to notify that and where the stats for this period are available. Default is `false`.
- `table_name`: Name of the Carto table to query to extract usage data. Default is `query_log_master`. *Note*: If `table_name` is provided, no time constraints will be applied to the content of the resulting reports unless the table name is the same as the default. Therefore, the table with the given name **must contain all and nothing but the records for the reporting period**.

<a name="examples-for-april-2016-usage"></a>
### Examples for April 2016 usage

<a name="default-usage-no-override-no-testing-no-github-process"></a>
#### Default usage: No override, no testing, no GitHub processing

```sh
curl -i -X POST -d "period=201604" http://tools-usagestats.vertnet-portal.appspot.com/admin/parser/init
```

<a name="overriding-an-existing-period"></a>
#### Overriding an existing period

```sh
curl -i -X POST -d "period=201604&force=true" http://tools-usagestats.vertnet-portal.appspot.com/admin/parser/init
```

<a name="storing-on-github-and-sending-notification-issue"></a>
#### Storing on GitHub and sending notification issue

```sh
curl -i -X POST -d "period=201604&github_store=true&github_issue=true" http://tools-usagestats.vertnet-portal.appspot.com/admin/parser/init
```

<a name="using-a-custom-table"></a>
#### Using a custom table

```sh
curl -i -X POST -d "period=201604&table_name=query_log_201604" http://tools-usagestats.vertnet-portal.appspot.com/admin/parser/init
```

<a name="restart-after-failure"></a>
## Restart after failure

Thanks to the modular structure of the application, one can easily restart the process at almost any point without pain. Each step has its own request handler that can be called directly passing the required parameters. Besides, for long-running tasks like storing all reports on GitHub, the process enters a loop that processes batches of reports until it finishes or receives a DeadlineExceededError from App Engine. In the latter case, it respawns taking the last (unfinished) batch of reports.

<a name="scenario-1-failed-in-the-middle-of-storing-issues-on-github"></a>
### Scenario 1, failed in the middle of storing issues on GitHub

Let's assume you forgot to call the `datasets` setup process and launched the main task with an incomplete collection of dataset information. This is what would likely happen:

* `init` would end successfully
* `get_events` would end successfully, extracting the events to parse
* `process_events` would end successfully, storing the reports in the datastore
* `github_store` would **fail** eventually, when trying to get info from a dataset that is not in the datastore. The process will halt here. **NOTE**: As of 2018-10-11, gbifdatasetids found in the logs but not found in the data store are skipped with the Report entities' 'stored' property set to True. This is to avoid endless loops when an incorrect gbifdatasetid was actually stored in the logs and will never appear in the Dataset Entity list. 

At this point, you have all reports in the datastore, some of them with the `stored` property set to `True` and others (the ones after and including the one that failed) set to `False`, and all of them with the `issue_sent` property set to `False` (since this process did not execute yet). The correct way to proceed is as follows:

1. Make a request to the [datasets setup handler](#dataset-information-setup) so that the missing data are uploaded to the datastore
2. Optionally, remove Report Entities from the Datastore for Datasets that do not exist if those Datasets are in error (this happened for 456058db-f70b-4005-97ad-e08570cf0c56, which is an invalid gbifdatasetid that had been applied to some records in the portal index).
3. Make a request to the `github_store` endpoint, passing these two parameters exactly as you wrote them for the `init` request:
    * `period`
    * `github_issue`

The task will restart from the `github_store` endpoint and will process only those reports with `store = False`. After that, it will continue as usual depending on the value of the `github_issue` variable.

The `github_store` endpoint now also has an optional parameter `gbifdatasetid` which will allow processing of just one resource.