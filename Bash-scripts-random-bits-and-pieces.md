"Anything" I had to faced when writing bash scripts.

## Loop over array

```bash
MY_ARRAY=(records _keyvault)
for item in "${MY_ARRAY[@]}"
do
    echo $item
done
```