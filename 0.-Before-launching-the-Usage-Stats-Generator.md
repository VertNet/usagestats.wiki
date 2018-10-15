Before launching the usage stats
===

<!-- MarkdownTOC -->

1. [Update Dataset information](#update-dataset-information)
    1. [What](#what)
    1. [Why](#why)
    1. [Where](#where)
    1. [How](#how)
        1. [Getting data from CartoDB](#getting-data-from-cartodb)
        1. [Storing in Cloud Datastore](#storing-in-cloud-datastore)
1. [Run the Repository Name Checker](#run-the-repository-name-checker)
    1. [What](#what-1)
    1. [Why](#why-1)
    1. [Where](#where-1)
    1. [How](#how-1)

<!-- /MarkdownTOC -->

<a name="update-dataset-information"></a>
# Update Dataset information

<a name="what"></a>
## What

The Usage Stats Generator relies on having some available and updated information about the resources of the VertNet network. Ensuring the coherence of information between CartoDB registry tables and the Cloud Datastore is a hard task. Luckily, this setup tool allows batch-updating the information of all resources from CartoDB to the Cloud Datastore.

<a name="why"></a>
## Why

Some parts of the Usage Stats Generator require having the complete list of resources available in the Cloud Store. If this list is incomplete or inaccurate, the process will fail in a specific point.

To avoid that, please make sure to use this tool if you have any doubt about the completeness of the list.

<a name="where"></a>
## Where

The code for this tool can be found in `admin`/`setup`/`DatasetsSetup`

In order to use this service, make a `POST` call **with no parameters** to this URL:

> http://tools-usagestats.vertnet-portal.appspot.com/admin/setup/datasets

<a name="how"></a>
## How

This is basically a two-step process.

<a name="getting-data-from-cartodb"></a>
### Getting data from CartoDB

A query is made to the CartoDB SQL API using the `cartodb_query` method found in the `utils` module.

This query asks for the following information for all resources in `resource_staging` table whose `ipt` is true and which are in the VertNet `network`:

* `gbifdatasetid`
* `icode`
* `orgname`
* `github_orgname`
* `source_url`
* `github_reponame`
* `url`
* `gbifpublisherid`

<a name="storing-in-cloud-datastore"></a>
### Storing in Cloud Datastore

Once with all these data, the service creates a new `Dataset` entity for each entry of the table, and populates it with the provided information.

The definition of the `Dataset` entity can be found in the `models` module.

Then, the datasets are stored in the Datastore with a call to the `put_multi` method of the `ndb` module.

The response is a JSON document with the number of datasets successfully processed.

<a name="run-the-repository-name-checker"></a>
# Run the Repository Name Checker

<a name="what-1"></a>
## What

The Usage Stats Generator relies on having a complete coherence between the resources' names and the names of their GitHub repositories. Ensuring this coherence is a hard task. Luckily, this helper tool allows a fast check of the consistency of the GitHub naming between CartoDB and GitHub itself.


<a name="why-1"></a>
## Why

The name of the GitHub organization stored in the `github_orgname` field in the CartoDB registry table must match the actual name of the organization, and the name of the GitHub repository stored in the `github_reponame` field in the CartoDB registry table must match the actual name of the repository. Otherwise, the general process will fail in a specific point.

To avoid that, please make sure to use this tool every time you are going to extract usage stats of any month, just before launching the main process.

<a name="where-1"></a>
## Where

The code for this tool can be found in `admin`/`tools`/`RepoChecker`

In order to use this service, make a `GET` or `POST` call **with no parameters** to this URL:

> http://tools-usagestats.vertnet-portal.appspot.com/admin/tools/repo_checker

<a name="how-1"></a>
## How

The process starts by getting all the organization and repository names for all resources whose `ipt` is true and which belong to the VertNet `network`. This is done by making a CartoDB call using the `cartodb_query` method of the `util` module.

Then, for each of the `orgname/reponame` pairs, the tool checks if there is an existing GitHub organization and repository name combination that matches. This is done by extracting a list of all repositories for a given orgname and checking if the provided reponame is in the list.

In order to improve efficiency, rather than in series, this is done in parallel using the RPC libraries of the `urlfetch` module.

If there is no mismatch in any CartoDB name, the tool returns a JSON document with a "success" message. Otherwise, it returns a list of mismatches with names **as they appear in the CartoDB registry table**.