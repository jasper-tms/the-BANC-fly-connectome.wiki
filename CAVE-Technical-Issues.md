# BANC+FANC CAVE Questions

This is an on-going list of technical questions & issues encountered as part of [BANC](https://banc.community/) and [FANC](https://fanc.community/), both of which are hosted by the CAVE deployment at `cave.fanc-fly.com`.

## Live queries to views

The view `somas_v1` is a masking view of somas. We are unable to do filtered live queries, despite `live_compatible=True` in `analysisviews`. [[CAVE Live Live Query](https://caveclient.readthedocs.io/en/latest/api/caveclient.html#caveclient.materializationengine.MaterializationClientV3.live_live_query)]

## Materialized views

We have created several views which take a while to compute. What infrastructure would be needed to have the materialization engine generate these are a _materialized_ view with each version and also be queryable? (e.g., daily synapse counts by neuron)

## Reference tables in materializations

We created `synapses_v1_regions_test` as a reference tables on `synapses_v1` for identification of brain regions.
On top of it, we created a test view `synapses_v1_neuron_region` to summary the locations. Unfortunately, this does not run on materialized versions since the underlying references table is not copied.

## Table deletion (listing)

FANC has a number of tables that have been marked deleted but remain resident in the database, and in every materialization.
We noticed tables marked `valid=False` are *not* included. What is the expected behavior with `deletion` and `valid`?
Should we be marking these tables invalid?

## Table deletion (actual removal)
~6 months ago, the process of manually deleting a table and removing it from `analysistables` would cause CAVE to hang. Has this bug been fixed?
