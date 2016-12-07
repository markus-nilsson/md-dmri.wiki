# Scattered notes on nomenclature and coding syntax

Generally, avoid capital letters in variable and function names.

## Variable names

* Use prefixes 'c' and 'n' for counter and number variables, for example, `c_item` and `n_item` 
* The 'ind' prefix refers to an array of indices

## Function names

* Function names should be constructed as [package]_[action], where 'package' is for example 'mdm_xps' for functions dealing with "multidimensional data management" and the "eXperimental parameter structure", and 'action' can be 'load' for loading an xps (e.g. full name is mdm_xps_load). This way, the verb describing what the function does tends to end up last in the name.

* Use 'read' and 'write' rather than 'load' and 'save', except when dealing with '.mat'-files. 

* See [implementation details](https://github.com/markus-nilsson/md-dmri/tree/master/methods#implementation-details) for information on naming of method functions



