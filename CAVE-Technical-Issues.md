# BANC+FANC CAVE Questions

This is an on-going list of technical questions & issues encountered as part of [BANC](https://banc.community/) and [FANC](https://fanc.community/), both of which are hosted by the CAVE deployment at `cave.fanc-fly.com`.

## Materialization

### Failed runs

~48 (10%) of materializations still report "RUNNING".

What causes a run to get stuck? Can they be manually invoked?

### Never ending `live_live` updates

> *jasper* live_live_query returns an HTTPError: `"werkzeug.exceptions.NotAcceptable: 406 Not Acceptable: There are 1 annotations that need supervoxel lookups, wait till new annotation ingest is done or pick an less recent timestamp\\n"]}\n` for the table where the ingest is hanging, but other tables are still responsive
([MaterializationEngine::shared_tasks.py]

(https://github.com/CAVEconnectome/MaterializationEngine/blob/173ed21636ba8aeb0793945ab05c87855decd05c/materializationengine/shared_tasks.py#L123))


### Random days skipped
> *forrestc*: i’m not sure. i would have to check the logs and double check the schedule to make sure there isn’t some weird loophole
> due to the nature of cron its not so simple as just saying we are running every day because you want to run with different parameters some days (to get monthlies)

## Using views
### Live queries to views

The view `somas_v1` is a masking view of somas. We are unable to do filtered live queries, despite `live_compatible=True` in `analysisviews`. [[CAVE Live Live Query](https://caveclient.readthedocs.io/en/latest/api/caveclient.html#caveclient.materializationengine.MaterializationClientV3.live_live_query)]

### Materialized views

We have created several views which take a while to compute. What infrastructure would be needed to have the materialization engine generate these are a _materialized_ view with each version and also be queryable? (e.g., daily synapse counts by neuron)

## Reference tables in materializations

We created `synapses_v1_regions_test` as a reference tables on `synapses_v1` for identification of brain regions.
On top of it, we created a test view `synapses_v1_neuron_region` to summary the locations. Unfortunately, this does not run on materialized versions since the underlying references table is not copied.

## Table deletion
### Continued access after deletion

FANC has a number of tables that have been marked deleted but remain resident in the database, and in every materialization.
We noticed tables marked `valid=False` are *not* included. What is the expected behavior with `deletion` and `valid`?
Should we be marking these tables invalid?

### Actual deletion (removing from database)
~6 months ago, the process of manually deleting a table and removing it from `analysistables` would cause CAVE to hang. Has this bug been fixed?
