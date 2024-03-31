## cell_info
[Link to table on CAVE](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord/table/cell_info)

This table contains information about cell types (e.g. `sensory neuron` vs `motor neuron`) and cell anatomy (e.g. `descending` vs `ascending`, `soma on left` vs `soma on right`). This is a hierarchically organized table – after a general annotation like `sensory neuron` is added, further annotations can be added to specify finer cell types, for instance `chordotonal neuron`, and then even finer with `claw chordotonal neuron`.

Proofreaders can query and upload to this table easily via the Slack app [@banc-bot](banc‐bot-user-manual).

Here is the full list of annotations that can be posted to / found in this table:

### primary class
- sensory neuron
  - chordotonal neuron
    - club chordotonal neuron
    - claw chordotonal neuron
    - hook chordotonal neuron
  - bristle neuron
  - hair plate neuron
  - campaniform sensillum neuron
- central neuron `(any neuron that stays within the central nervous system, i.e. the brain and/or VNC)`
- motor neuron
  - leg motor neuron
    - T1 leg motor neuron
    - T2 leg motor neuron
    - T3 leg motor neuron
  - neck motor neuron
  - wing motor neuron
  - haltere motor neuron
  - abdominal motor neuron
- efferent non-motor neuron
  - UM neuron
    - T1 leg UM neuron
    - T2 leg UM neuron
    - T3 leg UM neuron
    - neck UM neuron
    - wing UM neuron
    - haltere UM neuron
    - abdominal UM neuron
- glia
  - trachea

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

## proofreading_notes
[Link to table on CAVE](https://cave.fanc-fly.com/annotation/views/aligned_volume/brain_and_nerve_cord/table/proofreading_notes)

This table contains information about how well proofread a neuron is. The terms that this table currently accepts are:
- `spans neck` (the neuron's branch in the neck connective is correctly continued all the way between the brain and the VNC)
- `no major merge errors`
- `backbone proofread` (the neuron has all of its major branches, and it doesn't have any large branches that belong to other neurons or glia)
- `publication quality`

Proofreaders can query and upload to this table easily via the Slack app [@banc-bot](banc‐bot-user-manual).