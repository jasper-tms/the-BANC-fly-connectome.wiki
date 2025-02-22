We currently store information about cells in a few different [CAVE tables](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord?middle_auth_url=global.daf-apis.com%2Fsticky_auth):
- [cell_info](#cell_info): Cell type information.
- [backbone_proofread](#backbone_proofread): Whether a neuron has received a first pass of proofreading to correct all major errors.
- [neck_connective_y92500](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord/table/neck_connective_y92500): Neurons that pass through the neck connective.
- [peripheral_nerves](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord/table/peripheral_nerves): Neurons that pass through peripheral nerves (sensory and motor neurons).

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
- CNS neuron `(any neuron that stays within the central nervous system, i.e. the brain and/or VNC)`
  - <details><summary>optic lobe intrinsic (click to see subtypes)</summary>

    - centrifugal
      - C2
      - C3
    - distal medulla
      - Dm1
      - Dm2
      - Dm3p
      - Dm3q
      - Dm3v
      - Dm4
      - Dm6
      - Dm8a
      - Dm8b
      - Dm9
      - Dm10
      - Dm11
      - Dm12
      - Dm13
      - Dm14
      - Dm15
      - Dm16
      - Dm17
      - Dm18
      - Dm19
      - Dm20
    - distal medulla dorsal rim area
      - DmDRA1
      - DmDRA2
    - lamina intrinsic
      - Lai
    - lamina monopolar
      - L1
      - L2
      - L3
      - L4
      - L5
    - lamina tangential
      - Lat
    - lamina wide field
      - Lawf1
      - Lawf2
    - lobula intrinsic
      - Li01
      - Li02
      - Li03
      - Li04
      - Li05
      - Li06
      - Li07
      - Li08
      - Li09
      - Li10
      - Li11
      - Li12
      - Li13
      - Li14
      - Li15
      - Li16
      - Li17
      - Li18
      - Li19
      - Li20
      - Li21
      - Li22
      - Li23
      - Li24
      - Li25
      - Li26
      - Li27
      - Li28
      - Li29
      - Li30
      - Li31
      - Li32
      - Li33
    - lobula lobula plate tangential
      - LLPt
    - lobula medulla amacrine
      - CT1
      - LMa1
      - LMa2
      - LMa3
      - LMa4
      - LMa5
    - lobula medulla tangential
      - LMt1
      - LMt2
      - LMt3
      - LMt4
    - lobula plate intrinsic
      - LPi01
      - LPi02
      - LPi03
      - LPi04
      - LPi05
      - LPi06
      - LPi07
      - LPi08
      - LPi09
      - LPi10
      - LPi11
      - LPi12
      - LPi13
      - LPi14
      - LPi15
    - medulla intrinsic
      - Mi1
      - Mi2
      - Mi4
      - Mi9
      - Mi10
      - Mi13
      - Mi14
      - Mi15
    - medulla lobula lobula plate amacrine
      - Am1
    - medulla lobula tangential
      - MLt1
      - MLt2
      - MLt3
      - MLt4
      - MLt5
      - MLt6
      - MLt7
      - MLt8
    - photoreceptors
      - R1-R6
      - R7
      - R8
    - proximal distal medulla tangential
      - PDt
    - proximal medulla
      - Pm01
      - Pm02
      - Pm03
      - Pm04
      - Pm05
      - Pm06
      - Pm07
      - Pm08
      - Pm09
      - Pm10
      - Pm11
      - Pm12
      - Pm13
      - Pm14
    - serpentine medulla
      - Sm01
      - Sm02
      - Sm03
      - Sm04
      - Sm05
      - Sm06
      - Sm07
      - Sm08
      - Sm09
      - Sm10
      - Sm11
      - Sm12
      - Sm13
      - Sm14
      - Sm15
      - Sm16
      - Sm17
      - Sm18
      - Sm19
      - Sm20
      - Sm21
      - Sm22
      - Sm23
      - Sm24
      - Sm25
      - Sm26
      - Sm27
      - Sm28
      - Sm29
      - Sm30
      - Sm31
      - Sm32
      - Sm33
      - Sm34
      - Sm35
      - Sm36
      - Sm37
      - Sm38
      - Sm39
      - Sm40
      - Sm41
      - Sm42
      - Sm43
    - T neuron
      - T1
      - T2
      - T2a
      - T3
      - T4a
      - T4b
      - T4c
      - T4d
      - T5a
      - T5b
      - T5c
      - T5d
    - translobula plate
      - Tlp1
      - Tlp4
      - Tlp5
      - Tlp14
    - transmedullary
      - Tm1
      - Tm2
      - Tm3
      - Tm4
      - Tm5a
      - Tm5b
      - Tm5c
      - Tm5d
      - Tm5e
      - Tm5f
      - Tm7
      - Tm8a
      - Tm8b
      - Tm9
      - Tm16
      - Tm20
      - Tm21
      - Tm25
      - Tm27
      - Tm31
      - Tm32
      - Tm33
      - Tm34
      - Tm35
      - Tm36
      - Tm37
    - transmedullary Y
      - TmY3
      - TmY4
      - TmY5a
      - TmY9q
      - TmY9q__perp
      - TmY10
      - TmY11
      - TmY14
      - TmY15
      - TmY16
      - TmY20
      - TmY31
    - Y neuron
      - Y1
      - Y3
      - Y4
      - Y11
      - Y12
  </details>

  - visual projection
  - visual centrifugal
  - central brain intrinsic
  - VNC intrinsic
- efferent neuron `(has a cell body in the central nervous system & axon leaves through a peripheral nerve to innervate something in the body – see also the section below "body part innervated")`
  - motor neuron `(a neuron that releases glutamate directly onto muscle fibers to cause them to them contract)` 
  - UM neuron `(unpaired median neuron – an efferent neuron with its soma on the midline, typically octopaminergic)`
  - endocrine neuron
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

### soma region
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
- leg local `(arbor is entirely within one leg's neuromere, or within the left+right neuromeres for a left+right leg pair)`
  - T1 leg local
  - T2 leg local
  - T3 leg local

### left-right projection pattern
- unilateral `(all synaptic connections are on one side of the midplane)`
- bilateral `(makes synaptic connections on both sides of the midplane)`
- midplane `(all or nearly all branches stay near the midplane)`

### body part innervated
Note that these annotations can apply to both sensory neurons and motor neurons
- innervates antenna
  - innervates scape
  - innervates pedicel
  - innervates funiculus
    - innervates sacculus
  - innervates arista
- innervates maxillary palp
- innervates proboscis
- innervates retina
- innervates ocelli
- innervates neck
- innervates corpus cardiacum
- innervates corpus allatum
- innervates aorta
- innervates leg
  - innervates T1 leg
    - innervates thorax
    - innervates thorax-coxa joint
    - innervates coxa
    - innervates coxa-trochanter joint
    - innervates trochanter
    - innervates femur
    - innervates femur-tibia joint
    - innervates tibia
    - innervates tarsus
  - innervates T2 leg
    - innervates thorax
    - innervates thorax-coxa joint
    - innervates coxa
    - innervates coxa-trochanter joint
    - innervates trochanter
    - innervates femur
    - innervates femur-tibia joint
    - innervates tibia
    - innervates tarsus
  - innervates T3 leg
    - innervates thorax
    - innervates thorax-coxa joint
    - innervates coxa
    - innervates coxa-trochanter joint
    - innervates trochanter
    - innervates femur
    - innervates femur-tibia joint
    - innervates tibia
    - innervates tarsus
- innervates wing
- innervates haltere
- innervates spiracle
- innervates abdomen

### muscle innervated
These muscle names come from [Azevedo, Lesser, Phelps, Mark et al. 2024 _Nature_](https://fanc.community/Connectomic-reconstruction-of-a-female-Drosophila-ventral-nerve-cord-%28Azevedo%2C-Lesser%2C-Phelps%2C-Mark-et-al.-2024-Nature%29)
- innervates tergopleural promotor
- innervates pleural promotor
- innervates pleural remotor and abductor
- innervates sternal anterior rotator
- innervates sternal posterior rotator
- innervates sternal adductor
- innervates tergotrochanter extensor
- innervates sternotrochanter extensor
- innervates trochanter extensor
- innervates trochanter flexor
- innervates accessory trochanter flexor
- innervates femur reductor
- innervates tibia extensor
- innervates tibia flexor
- innervates accessory tibia flexor
- innervates tarsus depressor
- innervates tarsus retro depressor
- innervates tarsus levator
- innervates long tendon muscle
  - innervates long tendon muscle 2
  - innervates long tendon muscle 1
- innervates indirect flight muscle
  - innervates dorsal longitudinal muscle
  - innervates dorsoventral muscle
- innervates wing steering muscle
- innervates wing tension muscle


## backbone_proofread
[Link to table on CAVE](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord/table/backbone_proofread)

This table lists cells that have received a first pass of proofreading (usually between 5 and 60 minutes of work), meaning the overall morphology of the cell is expected to be correct. Many small branches may still be missing at this point, but future proofreading is not expected to radically alter the shape or connectivity of the neuron.

## proofreading_notes
This table contains additional text tags that have been placed on neurons in the process of proofreading. The table accepts a fixed list of terms:
- thoroughly proofread `(a step up from "backbone_proofread" – this means nearly that you can assume that any future edits won't do anything more than add or subtract a small number of synapses / a few short thin branches)`
- soma is damaged `(damage to the nervous system has made it impossible to connect this segment with its soma)`
- arbor is damaged `(damage to the nervous system has made it impossible to complete the main arbor of this segment)`
- merge monster `(giant difficult-to-proofread objects that existed in the initial AI-generated segmentation and have not yet been split apart into realistic cells)`