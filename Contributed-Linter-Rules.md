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