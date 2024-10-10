### 1. Load Python Environment
Any python environment which has `PyYAML` module installed works for `yaml-tools`.    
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
git clone https://github.com/RRFSx/yaml-tools.git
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

#### (3) edit an element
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
The above example shows how we can use piping to modify multiple elements in one command line.
#### (4). Append an element
```
yquery mini02.yaml "demo/configuration/detail/0/meaning" dump |\
  yquery mini01.yaml "demo/configuration/detail/0/meaning/0" append=pipe
```
The first `yquery` command outputs a list of 4 items. The second `yquery` command append these 4 items to the corresponding list in `mini01.yaml`. We have to add `/0` at the end of the second query string to let `yquery` know that we want to make edits at that nesting level (here `0` is a place holder and any digits will work)
```
yquery mini02.yaml "demo/configuration/detail" dump |\
  yquery mini01.yaml "demo/configuration/detail/0" append=pipe
```
Compare the outputs from the above two "append" examples and you can see they append lists at different nesting levels.

#### (5). Delete an element
```
yquery 131var.yaml dump
yquery 131var.yaml "test" delete
```
The above example shows how to remove the "test" section in a YAML file

#### (6). ybreakdown
```
ybreakdown mini01.yaml
```
A directory `bd_mini01.yaml/` is created and the directory structure mimics the nesting structure in `mini01.yaml`

#### (7). ymergeList
```
ymergeList mini01.yaml "demo/configuration/detail" mini02.yaml mini03.yaml mini04.yaml
```
This merges four yaml files into one and hence expands the list paired with the key specified by the query string.
```
ymergeList 131var.yaml "cost function/observations/observers" 233var.yaml 188var.yaml > combine.yaml
```
This merges three different types of observations (131, 233, 188) into one 3DEnVAR yaml file.

#### (8). Play with other JEDI yaml files
```
yquery rrfs_mpasjedi_2024052700_Ens3Dvar.yaml
yquery rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function"
yquery rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/background"
yquery rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/background" traverse
yquery rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/background" dump > background.yaml
vi background.yaml
yquery rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/observations/observers/0/obs filters/0/action" traverse
yquery rrfs_mpasjedi_2024052700_Ens3Dvar.yaml "cost function/observations/observers/0/obs filters/0/action" dump
```
```
ybreakdown rrfs_mpasjedi_2024052700_Ens3Dvar.yaml
cd "bd_rrfs_mpasjedi_2024052700_Ens3Dvar.yaml/cost function/observations/observers"
```
Under the `observers` subdirectory, you can see 16 observers and you can compare configurations from different observers.
