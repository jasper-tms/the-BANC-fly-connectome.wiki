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

<details><summary>Click to see an example of `client.annotation.delete_table()` not really doing anything (in FANC):</summary>

```python
In [2]: client.annotation.get_table_metadata('proofread_by_andrewcook')
Out[2]: 
{'id': 67,
 'schema_type': 'proofreading_boolstatus_user',
 'table_name': 'proofread_by_andrewcook__mar2021_prod',
 'valid': True,
 'created': '2023-04-07T15:11:24.832055',
 'deleted': None,
 'user_id': '2660',
 'description': 'A collection of cells that Andrew Cook has marked as being proofread.',
 'notice_text': None,
 'reference_table': None,
 'flat_segmentation_source': None,
 'write_permission': 'PRIVATE',
 'read_permission': 'PUBLIC',
 'last_modified': '2023-04-07T15:11:21.455458',
 'segmentation_source': None,
 'pcg_table_name': 'mar2021_prod',
 'last_updated': '2025-02-22T10:10:01.184708',
 'annotation_table': 'proofread_by_andrewcook',
 'voxel_resolution': [4.3, 4.3, 45.0]}

In [3]: client.materialize.live_live_query('proofread_by_andrewcook', 'now')
WARNING:root:Deprecation: this method is to facilitate beta testing of this feature,             it will likely get removed in future versions. 
Out[3]: 
   id                          created valid  ...   pt_supervoxel_id          pt_root_id            pt_position
0   1 2023-04-07 15:11:21.212328+00:00     t  ...  73539806579642013  648518346486614449  [43232, 134024, 4218]

[1 rows x 9 columns]

In [4]: client.annotation.delete_table('proofread_by_andrewcook')
Out[4]: True

In [5]: client.annotation.get_table_metadata('proofread_by_andrewcook')
Out[5]: 
{'id': 67,
 'schema_type': 'proofreading_boolstatus_user',
 'table_name': 'proofread_by_andrewcook__mar2021_prod',
 'valid': True,
 'created': '2023-04-07T15:11:24.832055',
 'deleted': None,
 'user_id': '2660',
 'description': 'A collection of cells that Andrew Cook has marked as being proofread.',
 'notice_text': None,
 'reference_table': None,
 'flat_segmentation_source': None,
 'write_permission': 'PRIVATE',
 'read_permission': 'PUBLIC',
 'last_modified': '2023-04-07T15:11:21.455458',
 'segmentation_source': None,
 'pcg_table_name': 'mar2021_prod',
 'last_updated': '2025-02-22T10:10:01.184708',
 'annotation_table': 'proofread_by_andrewcook',
 'voxel_resolution': [4.3, 4.3, 45.0]}
```

### Actual deletion (removing from database)
~6 months ago, the process of manually deleting a table and removing it from `analysistables` would cause CAVE to hang. Has this bug been fixed?
