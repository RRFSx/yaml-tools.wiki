### Load Python Environment
Any python environment which has `PyYAML` module installed.    
For NOAA RDHPCS (Hera/Jet/Orion/Hercules), RDASApp's EVA Python environment meets this requirement.
```
git clone https://github.com/NOAA-EMC/RDASApp
cd RDASApp
source ush/load_eva.sh
```

### Clone and load `yaml-tools`
```
mkdir -p /tmp/$USER
cd /tmp/$USER
git clone https://github.com/rrfsx/yaml-tools.git
cd yaml-tools
module use modulefiles
module load yaml-tools
```

### Use `yaml-tools`