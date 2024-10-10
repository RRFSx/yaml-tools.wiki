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
```
yquery mini01.yaml "demo/configuration/detail/0/meaning/4/L" edit=letters |\
  yquery pipe "demo/configuration/suite" edit=yaml
```
The above example shows how we can use piping to modify multiple elements.
### 4. Append an element
```
yquery mini02.yaml "demo/configuration/detail/0/meaning" dump |\
  yquery mini01.yaml "demo/configuration/detail/0/meaning/0" append=pipe
```
The first `yquery` command outputs a list of 4 items. The second `yquery` command append these 4 items to the corresponding list in `mini01.yaml`
```
yquery mini02.yaml "demo/configuration/detail" dump |\
  yquery mini01.yaml "demo/configuration/detail/0" append=pipe
```

### 5. Delete an element
```
yquery 131var.yaml dump
yquery 131var.yaml "test" delete
```
The above example shows how to remove the "test" section in a YAML file

### 6. ybreakdown
```
ybreakdown mini01.yaml
```
A directory `bd_mini01.yaml/` is created and the directory structure mimics the nesting structure in `mini01.yaml`

### 7. ymergeList
```
ymergeList mini01.yaml "demo/configuration/detail" mini02.yaml mini03.yaml mini04.yaml
```
```
ymergeList 131var.yaml "cost function/observations/observers" 233var.yaml 188var.yaml > combine.yaml
```
This merges three different types of observations (131, 233, 188) into one 3DEnVAR yaml file.

### 8. Play with other sample JEDI yaml files
```
./yquery samples/rrfs_mpasjedi_2024052700_Ens3Dvar.yaml
./yquery samples/rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function"
./yquery samples/rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/background"
./yquery samples/rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/background" traverse
./yquery samples/rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/background" dump > background.yaml
vi background.yaml
./yquery samples/rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/observations/observers/0/obs filters/0/action" traverse
./yquery samples/rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/observations/observers/0/obs filters/0/action" dump
```
```
./ybreakdown samples/rrfs_mpasjedi_2024052700_Ens3Dvar.yaml
cd rrfs_mpasjedi_2024052700_Ens3Dvar.yaml/cost function/observations/observers
```
Under the `observers` subdirectory, you can see 16 observers and you can compare configurations from different observers.
