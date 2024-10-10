### 1. Load Python Environment
Any python environment which has `PyYAML` module installed.    
For NOAA RDHPCS (Hera/Jet/Orion/Hercules), RDASApp's EVA Python environment meets this requirement.
```
git clone https://github.com/NOAA-EMC/RDASApp
cd RDASApp
source ush/load_eva.sh
```

### 2. Clone and load `yaml-tools`
```
mkdir -p /tmp/$USER
cd /tmp/$USER
git clone https://github.com/rrfsx/yaml-tools.git
cd yaml-tools
module use modulefiles
module load yaml-tools
cd samples
```

### 3. Use `yaml-tools`
#### (1) ycheck
```
ycheck mini01.yaml
ycheck mini01.yaml dump
```

#### (2) yquery
```
yquery mini01.yaml
yquery mini01.yaml traverse
yquery mini01.yaml dump
yquery mini01.yaml "demo/configuration/detail/0/meaning" dump
```

### (3) edit an element
```
yquery mini01.yaml "demo/configuration/detail/0/meaning/4/L" dump
yquery mini01.yaml "demo/configuration/detail/0/meaning/4/L" edit=Letters
```
The above yquery/edit command changed the value of `Laptop` to `Letters`
```
yquery mini02.yaml "demo/configuration/detail/0/meaning" dump | \
   yquery mini01.yaml "demo/configuration/detail/0/meaning" edit=pipe
```
In the above, the first `yquery` command dumps the list paired with the `.../meaning` key from `mini02.yaml` and pipe it to another `yquery` command where the corresponding element from `mini01.yaml` is replaced and the output is as follows:
```
demo:
  configuration:
    suite: YAML
    detail:
    - meaning:
      - Y: Yet
      - A: Another
      - M: Markup
      - L: Language
```
