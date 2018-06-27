The config folder is like the following:

```
+ config
  + kt-skript
     + general.conf
     + default.imports
     + scripts
        + script1.ktskript
        + otherScript.ktskript
        + complex
          + complex.ktskript
          + complex.imports
```

Let's breaks this down:

## `general.conf`

Here are some settings for the plugin:

```
# How often the script files should be checked for changes.
script-update-interval="3s"

# Useful for debugging the imports.
output-scripts-to-console=true

# Read the docs to learn more.
warn-about-multiple-compile-requests=true
```