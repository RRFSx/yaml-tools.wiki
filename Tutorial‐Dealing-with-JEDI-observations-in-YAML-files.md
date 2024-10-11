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
### 3.1 split JEDI observers into individual YAML files
```
mkdir tmp
cd tmp
jediYSplitObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml
```
This command splits 16 observers into individual yaml files:
```
yamlobs.0.yaml   yamlobs.11.yaml  yamlobs.13.yaml  yamlobs.15.yaml  yamlobs.1.yaml  yamlobs.3.yaml  yamlobs.5.yaml  yamlobs.7.yaml  yamlobs.9.yaml
yamlobs.10.yaml  yamlobs.12.yaml  yamlobs.14.yaml  yamlobs.16.yaml  yamlobs.2.yaml  yamlobs.4.yaml  yamlobs.6.yaml  yamlobs.8.yaml
```
For EnKF YAML files, we need to add 'enkf' at the end of the command line, otherwise we will get an error message `KeyError: 'cost function'`
```
jediYSplitObsr.sh ../rrfs_mpasjedi_2024052700_getkf_observer.yaml enkf
```
If you compare two sets of 16 observer yaml files from Var and Enkf respectively, you will find that they are the same.

### 3.2 empty the observer section so as to check the core JEDI YAML data structure
```
jediYEmptyObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml
vi emptyobs.yaml
```
For EnKF YAML files, we need to add 'enkf' at the end of the command line.

### 3.3 Assemble any observer from step 3.1 to produce a one-observer DA-ready YAML file
```
jediYOneObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml yamlobs.0.yaml  > ens3dvar.0.yaml
jediYOneObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml yamlobs.5.yaml  > ens3dvar.5.yaml
jediYOneObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml yamlobs.8.yaml  > ens3dvar.8.yaml
jediYOneObsr.sh ../rrfs_mpasjedi_2024052700_Ens3Dvar.yaml yamlobs.16.yaml > ens3dvar.16.yaml
```
The first command line parameter is any DA-ready YAML file and the the second one is an observer file generated at step 3.1.  
For EnKF YAML files, we need to add 'enkf' at the end of the command line and before the redirection sign `>`.

### 3.4 Combine different observers into one merged YAML file for DA tests
```
jediYMergeVarObsr.sh ens3dvar.0.yaml ens3dvar.8.yaml > ens3dvar.0+8.yaml
jediYMergeVarObsr.sh ens3dvar.0.yaml ens3dvar.5.yaml ens3dvar.8.yaml > ens3dvar.0+5+8.yaml
jediYMergeVarObsr.sh ens3dvar.0.yaml ens3dvar.5.yaml ens3dvar.8.yaml ens3dvar.16.yaml > ens3dvar.0+5+8+16.yaml
vi ens3dvar.0+8.yaml
```
For EnKF YAML files, we use the command `jediYMergeEnkfObsr.sh`