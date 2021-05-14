"Anything" I had to faced when writing bash scripts.

## Location of the script inside the script

```bash
#!/usr/bin/env bash

SCRIPT_DIR=$(dirname "${BASH_SOURCE[0]}")
```

you can then use `SCRIPT_DIR` to refer to files relative to the script

## Loop over array

```bash
MY_ARRAY=(records _keyvault)
for item in "${MY_ARRAY[@]}"
do
    echo $item
done
```

## Assign multi line text to a variable

```bash
DESCRIPTION=$(cat << EOM
Please share the following KMS keystores secrets with application account xyz:
Admins group is the owner of these secrets.
EOM
)
```