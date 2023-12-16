# V1Module

The "fdroid-v1" module is used to download and import a
[Repo-Catalog](Glossar#Repo) in the [index-v1.json](Glossar#index-v1.json)
format from a [Repo](Glossar#Repo).

## V1Entity

The V1Domain defines [JSON-Entity](Glossar#JSON-Entity)s used by the [index-v1.json](Glossar#index-v1.json) format.

![](/k3b/F-Droid-Universal-Catalog/wiki/images/v1-domain.png)

V1Entities are similar to [FDroid Domain Entities](Domain#Entity) with one big difference:

* [V1 JSON Entities](Glossar#JSON-Entity) have master-detail-relations, [Database-Entity](Glossar#Database-Entity)s do not have master-detail-relations.

## V1Json

The fileformat of [index-v1.json](Glossar#index-v1.json) looks like this:

    {
        "repo": { ... [repo](Glossar#Repo)-info ... }
        "apps" : [
            { ... [app](Glossar#App)-info with [Packagename](Glossar#Packagename) and [localized](Glossar#Localized)-infos ... }
        ]
        "packages": {
            "[Packagename](Glossar#Packagename)":{ ... [version](Glossar#Version)-infos ...}
        }
    }

Example [index-v1.small.json](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/fdroid-v1/src/test/resources/exampledata/index-v1.small.json) 
that is used by automated tests.

## V1Import

* Each Xxx[V1 JSON Entity](Glossar#JSON-Entity) has a corresponding Xxx[Database-Entity](Glossar#Database-Entity).
* There is a XxxUpdateService that transfers Xxx[V1 JSON Entity](Glossar#JSON-Entity) to Xxx[Database-Entity](Glossar#Database-Entity).

![](/k3b/F-Droid-Universal-Catalog/wiki/images/v1-import.png)
