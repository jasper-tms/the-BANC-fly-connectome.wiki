## Training materials
- [The BANC proofreading and annotation demo](https://www.youtube.com/watch?v=9IXrXjh5jdw) (Video)
  - 18 mins for the basics / 44 mins for the basics plus additional proofreading and annotation demonstrations
- [FlyWire/FAFB training materials](https://docs.google.com/document/d/1ItdRpMybhx1ebjI41TQZDFIymfruk_GiZu4ztP6f3OM) / [FlyWire Proofreading Tips and Tricks](https://www.youtube.com/playlist?list=PLZlCbXsRJFCwjTWPMoGNrU37X4ELzdECk)
  - These materials are not specific to the BANC (they were made for the fly brain dataset FAFB), but they nevertheless contain useful information about connectomics, fly neurons, and neuroglancer that will help for doing work in the BANC.
- [Neuroglancer commands cheatsheet](https://docs.google.com/document/d/1tjy6axXvxVcfvrYiBbJsLTSx1Y3rTGI_HcXKETIqyiM/edit)
  - This cheatsheet was made for an earlier version of neuroglancer, but the majority of the buttons are the same between their version and the one we will be using.

## Try proofreading yourself
### [Link to the FANC sandbox](https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/5413919147425792)
This link uses spelunker, the version of neuroglancer we will use for the BANC, but takes you to work on a different connectome dataset (FANC, the Female Adult Nerve Cord). This specific FANC dataset is open access so anyone may edit it, and it won't be used for any science – it's **only** used for people like you to practice proofreading using spelunker. You may try out any buttons you wish, including doing merge and split proofreading operations on random neurons, without worrying that you're affecting important data. Use this to make sure you're comfortable with all the buttons in spelunker (some of which are explained below).

### How to use proofreading tools in spelunker
- Merging
  - Press `m` to enter merge mode
  - `Ctrl+click` on the source and the sink to select segments you want to merge. If the "auto-submit" box is checked, the merge will immediately be submitted.
  - If you don't have "auto-submit" on, you can draw as many links as you'd like to indicate many different merges you plan to do, then press `enter` to submit the merge(s) whenever you want.
- Splitting
  - Press `c` to enter multicut (split) mode
  - `Ctrl+click` to put some red points down
  - Press `g` to switch to blue point mode
  - `Ctrl+click" to put some blue points down
  - Press `enter` to submit the split
- Find path
  - Press `f` to enter find path mode
  - `Ctrl+click` on two points you want to find the path between
  - Press `enter` to find a path
