All these rules are either MUST or SHOULD rules for inclusion in default store.

# Name of plugins

* Plugin name must be in lowercase
* Words must be separated by -
* Words order must be valid in english
* The plugin name must not contain "plugin" (we already know it's a plugin) nor "custom" (all plugins are custom)

# Name of components

* Components name must be in lowercase
* Words must be separated by -
* Words order must be valid in english
* All components of a plugin must have a consistent naming (avoid inverting words order, excluding some words, ...)

## Datasets

* A dataset name MUST start by the plugin name (because DSS uses the component name as the fully qualified identifier)
* A dataset name MUST NOT include "dataset" or "custom"
* Ideally a dataset name is a noun group representing what the dataset displays

## Recipes

* A recipe name MUST start by the plugin name (because DSS uses the component name as the fully qualified identifier)
* A recipe name MUST NOT include "recipe" or "custom"
* A recipe name could be either a noun group when it's obvious, or a verbal group representing the action that the recipe performs (In plugin "my-geocoder", you could have a recipe "my-geocoder-compute-distance")
