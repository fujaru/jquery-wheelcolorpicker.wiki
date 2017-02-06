Some options and methods which are marked as _deprecated_ in v2 are now _obsolete_. 

Due to major change in HTML structure, CSS adjustments made in v1 is not compatible with v3.

## Changed Options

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

## Deprecated Options

### preserveWheel
The option has been renamed to `live`. Please note that the value is **inversed**.

When `preserveWheel` in v1 is set to `true`, set `live` to `false`.

When `preserveWheel` in v1 is set to `false`, set `live` to `true`.