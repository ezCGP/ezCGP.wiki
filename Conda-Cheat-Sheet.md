I started with a fresh conda environment with the conda-forge channel and then added the packages that I thought I would need. Then I exported the environment list into a yaml file. Done.

```
conda create -n ezcgp-py --file environment.yaml
```

Here is a bit of a cheat sheet list of commands:
* list all available environments `conda info --envs`
* launch a python environment `conda activate [env_name]`
* end the environment `conda deactivate`
* list all packages/modules in the environment `conda list --explicit`
* remove an environment `conda remove -n [env_name] --all`
