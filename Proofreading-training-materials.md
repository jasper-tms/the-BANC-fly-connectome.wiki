## Training materials
- [BANC Proofreading 101: Climb into Spelunker](https://blog.flywire.ai/2024/12/20/banc-proofreading-101-climb-into-spelunker/)
- [FlyWire/FAFB training materials](https://docs.google.com/document/d/1ItdRpMybhx1ebjI41TQZDFIymfruk_GiZu4ztP6f3OM) / [FlyWire Proofreading Tips and Tricks](https://www.youtube.com/playlist?list=PLZlCbXsRJFCwjTWPMoGNrU37X4ELzdECk)
  - These materials are not specific to the BANC (they were made for the fly brain dataset FAFB), but they nevertheless contain useful information about connectomics, fly neurons, and neuroglancer that will help for doing work in the BANC.
- [Proofreading and annotation demo](https://www.youtube.com/watch?v=9IXrXjh5jdw) (Video)
  - 18 mins for the basics / 44 mins for the basics plus additional proofreading and annotation demonstrations
- [Expert Proofreading Tips for the BANC](https://blog.flywire.ai/2024/12/20/expert-proofreading-tips-for-the-banc-brain-and-nerve-cord-dataset/)

## Try proofreading yourself

### [Link to the FAFB sandbox](https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/6657629189308416) / [Link to the FANC sandbox](https://spelunker.cave-explorer.org/#!middleauth+https://global.daf-apis.com/nglstate/api/v1/5413919147425792)
These links use spelunker, the version of neuroglancer we will use for the BANC, but they take you to work on a different connectome dataset – either FAFB, the Female Adult Fly Brain, or FANC, the Female Adult Nerve Cord. These specific FAFB and FANC datasets are open access so anyone including you may edit them, and they won't be used for any science – they're **only** used for people like you to practice proofreading using spelunker. You may try out any buttons you wish, including doing merge and split proofreading operations on random neurons, without worrying that you're affecting important data. Use this to make sure you're comfortable with all the buttons in spelunker (some of which are explained below).

### How to use proofreading tools in spelunker
- Merging
  - Press `m` to enter merge mode
  - `Ctrl+click` on the source and the sink to select segments you want to merge. If the "auto-submit" box is checked, the merge will immediately be submitted.
  - If you don't have "auto-submit" on, you can draw as many links as you'd like to indicate many different merges you plan to do, then press `enter` to submit the merge(s) whenever you want.
- Splitting
  - Press `c` to enter multicut (split) mode
  - `Ctrl+click` to put some red points down
  - Press `g` to switch to blue point mode
  - `Ctrl+click` to put some blue points down
  - Press `enter` to submit the split
- Find path
  - Press `f` to enter find path mode
  - `Ctrl+click` on two points you want to find the path between
  - Press `enter` to find a path
