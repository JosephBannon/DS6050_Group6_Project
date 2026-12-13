This repo is the code for the paper: https://www.overleaf.com/project/6abd8b81e1bc75b57404268c. 
The repo contains two notebook files that run the same set of nueral network models, the difference being one is at pixel size 64x64 and the other is at pixel size 96x96.

## Usage

**Reusing saved weights.** With `USE_SAVED_WEIGHTS = True` (the default, set in the next cell), any model whose checkpoint (`.pt`) already exists is loaded instead of retrained,
and its training curves are read from its `<checkpoint name>.history.json` file. 
Checkpoints are kept in `checkpoints/` and histories in `histories/`. Set it to `False` to retrain every model from scratch, for example after changing the training code or settings; 
otherwise stale checkpoints are reused silently.

NOTE: training can take upwards of an hour when training the entire pipeline  `USE_SAVED_WEIGHTS = False`.
