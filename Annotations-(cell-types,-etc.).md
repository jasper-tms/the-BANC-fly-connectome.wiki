We currently store information about cells in a few different [CAVE tables](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord?middle_auth_url=global.daf-apis.com%2Fsticky_auth):
- [cell_info](#cell_info): Cell type information.
- [backbone_proofread](#backbone_proofread): Whether a neuron has received a first pass of proofreading to correct all major errors.
- [neck_connective_y92500](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord/table/neck_connective_y92500): Neurons that pass through the neck connective.
- [peripheral_nerves](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord/table/peripheral_nerves) [_currently very incomplete_]: Neurons that pass through peripheral nerves (sensory and motor neurons).

<details>
<summary>Click here to see how to download tables using Python</summary>

You can download the contents of any one table in python as a pandas DataFrame via this sort of command:
```python
import banc
from datetime import datetime, timezone
client = banc.get_caveclient()
df = client.materialize.live_live_query('put a table name here', datetime.now(timezone.utc))
```

You can download the contents of all the tables via this command:
```python
import banc
annotations_series = banc.lookup.all_annotations(group_by_segid=True)
annotations_df = banc.lookup.all_annotations(group_by_segid=False)
```
</details>

## cell_info
[Link to table on CAVE](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord/table/cell_info)

This table contains information about cell types (e.g. `sensory neuron` vs `motor neuron`) and cell anatomy (e.g. `descending` vs `ascending`, `soma on left` vs `soma on right`). This is a hierarchically organized table – after a general annotation like `sensory neuron` is added, further annotations can be added to specify finer cell types, for instance `chordotonal neuron`, and then even finer with `claw chordotonal neuron`.

Proofreaders can query and upload to this table easily via the Slack app [@banc-bot](banc‐bot-user-manual).

Here is the full list of annotations that can be posted to / found in this table:

### primary class
- sensory neuron `(axon enters the central nervous system via a peripheral nerve to bring in signals from the body – see also the section below "body part innervated")`
  - chordotonal neuron
    - Johnston's organ neuron
    - club chordotonal neuron
    - claw chordotonal neuron
    - hook chordotonal neuron
  - bristle mechanosensory neuron
    - bristle mechanosensory neuron at gustatory sensillum
  - hair plate neuron
  - campaniform sensillum neuron
  - olfactory receptor neuron
  - gustatory neuron
  - thermosensory neuron
  - hygrosensory neuron
- central neuron `(any neuron that stays within the central nervous system, i.e. the brain and/or VNC)`
- efferent `(has a cell body in the central nervous system & axon leaves through a peripheral nerve to innervate something in the body – see also the section below "body part innervated")`
  - motor neuron `(a neuron that releases glutamate directly onto muscle fibers to cause them to them contract)` 
  - UM neuron `(unpaired median neuron – an efferent neuron with its soma on the midline, typically octopaminergic)`
  - endocrine
- glia `(for examples of glial subtypes, see image below from Kremer et al. 2017 Glia)`
  - trachea
  - astrocyte
  - cortex glia
  - ensheathing glia
  - perineural glia
  - subperineural glia  
![image](https://github.com/jasper-tms/the-BANC-fly-connectome/assets/23616964/7705ec5d-27f9-475a-bfc0-356715422266)

### hemilineage
0A, 0B, 1A, 1B, 2A, 3A, 3B, 4A, 4B, 5B, 6A, 6B, 7B, 8A, 8B, 9A, 9B, 10B, 11A, 11B, 12A, 12B, 13A, 13B, 14A, 14B, 15B, 16B, 17A, 18B, 19A, 19B, 20A/22A, 21A, 23B, 24A, 24B

### fast neurotransmitter
- cholinergic
- GABAergic
- glutamatergic

### other neurotransmitter
- dopaminergic
- histaminergic
- octopaminergic
- serotonergic
- tyraminergic

### soma side
- soma on left
- soma on midline
- soma on right

### soma segment
- soma in brain
  - soma in central brain
  - soma in optic lobe
- soma in VNC
  - soma in T1
  - soma in T2
  - soma in T3
  - soma in abdominal ganglion

### anterior-posterior projection pattern
- descending `(axon comes from the brain to the VNC via the neck connective)`
- ascending `(axon goes from the VNC to the brain via the neck connective)`
- local `(all synaptic inputs and outputs are within one neuropil)`
- intersegmental `(makes synaptic connections in multiple segments of the VNC)`

### left-right projection pattern
- unilateral `(all synaptic connections are on one side of the midplane)`
- bilateral `(makes synaptic connections on both sides of the midplane)`
- midplane `(all or nearly all branches stay near the midplane)`

### body part innervated
- innervates antenna
- innervates maxillary palp
- innervates proboscis
- innervates retina
- innervates retina
- innervates ocelli
- innervates neck
- innervates corpus cardiacum
- innervates corpus allatum
- innervates leg
  - innervates T1 leg
  - innervates T2 leg
  - innervates T3 leg
- innervates wing
- innervates haltere
- innervates spiracle
- innervates abdomen

## backbone_proofread
[Link to table on CAVE](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord/table/backbone_proofread)

This table lists cells that have received a first pass of proofreading (usually between 5 and 60 minutes of work), meaning the overall morphology of the cell is expected to be correct. Many small branches may still be missing at this point, but future proofreading is not expected to radically alter the shape or connectivity of the neuron.

## proofreading_notes
This table contains additional text tags that have been placed on neurons in the process of proofreading. The table accepts a fixed list of terms:
- thoroughly proofread `(a step up from "backbone_proofread" – this means nearly that you can assume that any future edits won't do anything more than add or subtract a small number of synapses / a few short thin branches)`
- damaged `(damage to the nervous system has made it impossible to connect together all the major parts [e.g. axon, dendrite, cell body] of the cell)`
- merge monster `(giant difficult-to-proofread objects that existed in the initial AI-generated segmentation and have not yet been split apart into realistic cells)`