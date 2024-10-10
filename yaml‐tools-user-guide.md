# yaml-tools

The YAML files are one of the core components of the JEDI system. Efficiently handling YAML files is crucial for utilizing JEDI in both research and operational development. We need simple, intuitive, and user-friendly command-line YAML tools to help scientists easily examine, compare, manipulate, and breakdown/assemble YAML files.

Python offers [PyYAML module](https://pypi.org/project/PyYAML/), which is powerful for developers to control details over YAML files. However, it comes with a learning curve, requires coding/debugging.

On the other hand, [`yq`](https://github.com/mikefarah/yq) a lightweight and portable command-line YAML, JSON and XML processor. While useful, it lacks a few key features that are essential for JEDI YAML file manipulation:   
* JEDI YAML files often include spaces in key names, such as `cost function`, but currently, as far as I know, `yq` does not support handling spaces in key names.
* `yq` does not provide a quick way to view top-level keys at a given nesting level.
* `yq` does not support traversing a YAML file to output a tree structure of its keys only.

A PyYaml-based `yaml-tools` repository is developed to address the above limitations. This repo includes the following utilities:

### NOTE:
* `< >` means `required`
* `[ ]` means `optional`
* `|` means `or`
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

### 1. `ycheck <file> [dump]`
This script just loads a yaml file and then dumps the data to stdout. If a yaml file contains non-standard elements, it will halt and provide detailed error information. Otherwise, it will produce a Python dictionary style outputs of the YAML content.    
The optional command line option `dump` will produce a normal YAML style outputs of the YAML conent.

### 2. `yquery <pipe|file> [querystr] [traverse|dump|edit=<pipe|file|string>|append=<pipe|file>|delete]`
This script queries a given element based on the given query string.   
- `pipe` means to read YAML data from the system standard input and hence this command be used in the command line piping.
- `file` means to read YAML data from a file. Eg. `yquery ./mini01.yaml`
- `querystr` is a query string mentioned in the above. If not specified, querystr will be an empty string which refers to the full YAML data at the topmost level.
- `traverse|dump|edit=|append=|delete` are the actions on the element referred by the given query string.
If the action parameter is not specified, `yquery` print out the keys or list size at the destination level prescribed by the query string.
- `traverse`: traverse the nesting structure of YAML subdata, starts from the destination level prescribed by the query string and descend into the end or leaf elements.
- `dump`: dump the YAML subdata prescribed by the query string in a normal YAML style to the standard output
- `edit=<pipe|file|string>`: modify the value of the YAML subdata prescribed by the query string. If the original value is a dict or a list, the new value will be read from the standard input (e.g through piping) or another yaml file; if literals, the new value comes from the right hand side of the `=` sign.
- `append=<pipe|file>`: append a key into a dictionary or an item into a list at the destination level prescribed by the query string. The new value will be read from the standard input (e.g through piping) or another yaml file. No change will be made if the query string returns a literal.
- `delete`: delete a key from a dictionary or an item from a list prescribed by the query string

### 3. `ybreakdonw`
This script breaks down a YAML file into individual elements, from top to bottom, and generates a corresponding directory tree. Each intermediate sub-YAML file is dumped into its respective directory, making it easy to examine a given YAML file structure step by step.   
`ybreakdown sample.yaml`