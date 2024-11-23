This page describes the views created in `brain_and_nerve_cord`. Views are automatically materialized by CAVE.

## somas_v1

`somas_v1a` includes representative points defined by the centroid of the bounding box. `somas_v1b` corrects this in cases where the point is incorrect.

```sql
CREATE VIEW somas_v1 AS
SELECT somas_v1a.id,
    somas_v1a.created,
    somas_v1a.deleted,
    somas_v1a.superceded_id,
    somas_v1a.valid,
    COALESCE(somas_v1b.pt_position, somas_v1a.pt_position) AS pt_position,
    COALESCE(somas_v1b__wclee_fly_cns_001.pt_supervoxel_id, somas_v1a__wclee_fly_cns_001.pt_supervoxel_id) AS pt_supervoxel_id,
    COALESCE(somas_v1b__wclee_fly_cns_001.pt_root_id, somas_v1a__wclee_fly_cns_001.pt_root_id) AS pt_root_id
   FROM (((somas_v1a
     JOIN somas_v1a__wclee_fly_cns_001 ON ((somas_v1a.id = somas_v1a__wclee_fly_cns_001.id)))
     LEFT JOIN somas_v1b ON (((somas_v1a.id = somas_v1b.target_id) AND (somas_v1b.deleted IS NULL) AND (somas_v1b.valid IS TRUE))))
     LEFT JOIN somas_v1b__wclee_fly_cns_001 ON ((somas_v1b.id = somas_v1b__wclee_fly_cns_001.id)));
```


