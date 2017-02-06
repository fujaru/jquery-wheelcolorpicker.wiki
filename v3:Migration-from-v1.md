## Options Changed

### validate
Previously, `validate` options is set to automatically format the input value. The option is now split into two options: `validate` and `autoFormat`.

When `validate` in v1 is set to `true`, set the following options in v3:
```
validate: true,
autoFormat: true
```

When `validate` in v1 is set to `false`, set the following options in v3:
```
validate: false,
autoFormat: false
```