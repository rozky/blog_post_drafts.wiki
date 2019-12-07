Add the following to `settings.json`

```
{
    "go.gopath": "<GOPATH>",
    "go.formatTool": "goimports",
    "go.useLanguageServer": true,
    "go.testTags": ["integration"],
    "go.buildFlags": ["-count=1"],
    "go.testFlags": ["-v"]
}
```

`"go.testFlags": ["-v"]` Will output logs produced by `fmt.Printf` or other in output console otherwise those are not being displayed

`"go.buildFlags": ["-count=1"],` Disable test cache

`"go.testTags": ["integration"],` Allows to run tagged tests, use whatever tag you want