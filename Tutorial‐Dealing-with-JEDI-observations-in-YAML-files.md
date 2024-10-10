`yaml-tools` provides a few bash scripts which wrap universal `yaml-tools` utilities and make it much simpler to deal with JEDI YAML files directly.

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

### 3. play with JEDI YAML files
#### 3.1 split JEDI observers into individual YAML files
```
mkdir tmp
cd tmp
jediSplitObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml
```
This command splits 16 observers into individual yaml files:
```
yamlobs.0.yaml   yamlobs.11.yaml  yamlobs.13.yaml  yamlobs.15.yaml  yamlobs.1.yaml  yamlobs.3.yaml  yamlobs.5.yaml  yamlobs.7.yaml  yamlobs.9.yaml
yamlobs.10.yaml  yamlobs.12.yaml  yamlobs.14.yaml  yamlobs.16.yaml  yamlobs.2.yaml  yamlobs.4.yaml  yamlobs.6.yaml  yamlobs.8.yaml
```
#### 3.2 empty the observer section so as to check other JEDI YAML parts easily
```
jediEmptyObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml
vi emptyobs.yaml
```

### 3.3 Assemble any observer from step 3.1 into a DA-ready YAML file
```
jediOneObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml yamlobs.0.yaml  > ens3dvar.0.yaml
jediOneObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml yamlobs.5.yaml  > ens3dvar.5.yaml
jediOneObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml yamlobs.8.yaml  > ens3dvar.8.yaml
jediOneObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml yamlobs.16.yaml  > ens3dvar.16.yaml
```

### 3.4 Combine different observations into one merged YAML file for variational or hybrid-variational DA tests
```
jediMergeVarObsr.sh ens3dvar.0.yaml ens3dvar.8.yaml > ens3dvar.0+8.yaml
jediMergeVarObsr.sh ens3dvar.0.yaml ens3dvar.5.yaml ens3dvar.8.yaml > ens3dvar.0+5+8.yaml
jediMergeVarObsr.sh ens3dvar.0.yaml ens3dvar.5.yaml ens3dvar.8.yaml ens3dvar.16.yaml > ens3dvar.0+5+8+16.yaml
vi ens3dvar.0+8.yaml
```
