#### `schema-property-name-snake-case` by [@pderaaij](https://github.com/pderaaij)

```json
{
    "name":"schema-property-name-snake-case",
    "object": "schema",
    "disabled": false,
    "description": "schema property must be in snake_case",
    "pattern": { "property": "$key", "omit": "properties/", "value": "^([a-z_])*$" }
}
```

#### `components-must-exist`

```yaml
name: components-must-exist
object: metadata.count
disabled: false
description: Components object must be present
truthy: components
```

#### `refs-must-exist`

```yaml
name: refs-must-exist
object: metadata.count
disabled: false
description: Reference objects must be present
truthy: reference
```