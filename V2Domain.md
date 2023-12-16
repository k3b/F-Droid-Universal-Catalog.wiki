# V2Module

The "fdroid-v2" module is used to download and import a
[Repo-Catalog](Glossar#Repo-Catalog) in the [index-v2.json](Glossar#index-v2.json)
format from a [Repo](Glossar#Repo).

The "fdroid-v2" format is a reimplementation of the "fdroid-v1" format.

Main Benefit: Allow incremental updates

## V2Entity

The V2Domain defines [JSON-Entity](Glossar#JSON-Entity)s used by the [index-v2.json](Glossar#index-v2.json) format.

![](/k3b/F-Droid-Universal-Catalog/wiki/images/v2-domain.png)

V2Entities are similar to [FDroid Domain Entities](Domain#Entity) with one big difference:

* [V2 JSON Entities](Glossar#JSON-Entity) have master-detail-relations, [Database-Entity](Glossar#Database-Entity)s do not have master-detail-relations.

## V2Json

The fileformat of [index-v2.json](Glossar#index-v2.json) looks like this:

    {
        "repo": { ... [repo](Glossar#Repo)-info ... }
        "packages": {
            "[Packagename](Glossar#Packagename)":{ ... [app](Glossar#App)-info with [version](Glossar#Version)-infos ...}
        }
    }

V2 replaces the V1-[localized](Glossar#Localized) block with translated vocabulary:

V1 example:
    "localized": {
        "en-US": {
            "name":{...},
            "summary": "my-en-summary-app"
        },
        "de": {...}
    }

V2 example:
    "summary": {
        "en-US": "my-en-summary-app",
        "de": "..."
    },
    "name": {...}

Example [V2TestData-index-v2.json](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/fdroid-v2/src/test/resources/exampledata/V2TestData-index-v2.json)
that is used by automated tests.

## V2Import

* Each Xxx[V2 JSON Entity](Glossar#JSON-Entity) has a corresponding Xxx[Database-Entity](Glossar#Database-Entity).
* There is a XxxUpdateService that transfers Xxx[V2 JSON Entity](Glossar#JSON-Entity) to Xxx[Database-Entity](Glossar#Database-Entity).

![](/k3b/F-Droid-Universal-Catalog/wiki/images/v2-import.png)
