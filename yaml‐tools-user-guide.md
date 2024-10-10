# yaml-tools

The YAML files are one of the core components of the JEDI system. Efficiently handling YAML files is crucial for utilizing JEDI in both research and operational development. We need simple, intuitive, and user-friendly command-line YAML tools to help scientists easily examine, compare, manipulate, and breakdown/assemble YAML files.

Python offers [PyYAML module](https://pypi.org/project/PyYAML/), which is powerful for developers to control details over YAML files. However, it comes with a learning curve, requires coding/debugging.

On the other hand, [`yq`](https://github.com/mikefarah/yq) a lightweight and portable command-line YAML, JSON and XML processor. While useful, it lacks a few key features that are essential for JEDI YAML file manipulation:   
* JEDI YAML files often include spaces in key names, such as `cost function`, but currently, as far as I know, `yq` does not support handling spaces in key names.
* `yq` does not provide a quick way to view top-level keys at a given nesting level.
* `yq` does not support traversing a YAML file to output a tree structure of its keys only.

A PyYaml-based `yaml-tools` repository is developed to address the above limitations. This repo includes the following utilities:

### NOTE:
* `< >` means required
* `[ ]` means options
* `querystr` refers to a string which describes the path from the top level key (or index if a list) to the destination level key (or index). It uses `/` to separate different keys/indices. Let's use the following YAML file as an example:
```
demo:
  configuration:
    suite: YAML
    detail:
      - meaning:
        - Y: Yelling
        - A: At
        - M: My
        - L: Laptop
```
So a query string `"demo/configuration/detail/0/meaning"` will return a list of 4 items and the value is as follows:
```
- Y: Yelling
- A: At
- M: My
- L: Laptop
```


### 1. `ycheck`
This script just loads a yaml file and then dumps data to stdout. If a yaml file contains non-standard elements, it will halt and provide detailed error information.   
`ycheck sample.yaml`
### 2. `yquery`
This script queries a given element using a query string.   
```
yquery sample.yaml ["key1/key2/0"] [traverse|dump|edit=""]
```
- `shallow` is the default behavior which output the top level keys at the current nesting level
- The query string consists a series of keys (or index for lists) from the top level to the target level
- The "edit=" action is still under development (only the leaf/end nodes can be modified)
### 3. `ybreakdonw`
This script breaks down a YAML file into individual elements, from top to bottom, and generates a corresponding directory tree. Each intermediate sub-YAML file is dumped into its respective directory, making it easy to examine a given YAML file structure step by step.   
`ybreakdown sample.yaml`