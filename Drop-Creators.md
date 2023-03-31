### THIS PAGE IS NOW OBSOLTE, DROP CREATORS WERE REPLACED BY LOOT_TABLES

Drop creators for trees are configurable via the tree pack Json system. Note that this is in early stages and will be developed upon and added to in future betas. 

## Description
Drop creators control which items a dynamic tree should drop. This comes in the form of four different drop types, as listed below: 

- Harvest [`dynamictrees:harvest`] - Defines the items the tree leaves drop when the tree is harvested. 
- Voluntary [`dynamictrees:voluntary`] - Defines the items the tree leaves drop randomly over time, usually their seeds.
- Leaves [`dyanmictrees:leaves`] - Defines the items the tree leaves drop when the leaves are destroyed individually by the player. 
- Logs [`dynamictrees:logs`] - Defines the items the tree branches drop when the tree is harvested. 

## Customisation
The Species Json has a new array property called `drop_creators`, which is where all custom drop creators will be defined. Just like with gen features, these can be added in two ways: 

1. A string which specifies the registry name of the drop creator. In this case the default configuration properties are used. 
2. A Json object which specified both the registry name of the drop creator under the `name` key, and the properties of the drop creator as an embedded object under the `properties` key. 

For example, adding a seed drop creator without any properties using the first method can be done as follows: 

```json
{
  "drop_creators": [
    "seed"
  ]
}
```

The species will now drop seeds. However, this can also be done with the second method if you wanted to increase the rarity, for example: 

```json
{ 
  "drop_creators": [
    {
      "name": "seed",
      "properties": {
        "rarity": 1.2
      }
    }
  ]
}
```

This structure applies to all [drop creator types](#types).

### Defaults
Below is the default drop creator configuration, if no `drop_creators` property is specified: 

```json
{
  "drop_creators": [
    "log",
    "seed",
    "stick"
  ]
}
```

These are cleared if a new list is defined so that if, for example, you didn't want any drop creators active you could do the following: 

```json
{
  "drop_creators": []
}
```

## Types
### Normal
The most simple drop creator, defining the drops to use for each "drop type". This drop creator's registry name is `dynamictrees:normal`. 

#### Properties
<table>
<tr>
<th>Key</th>
<th>Description</th>
<th>Valid Types</th>
<th>Default Value</th>
</tr>
<tr>
<td><code>drops</code></td>
<td>A map of drop types, as defined in the <a href="#description">description</a> section, to their drops object.</td>
<td>Json Object</td>
<td>Empty Map</td>
</tr>
</table>

The map above takes a drops object for each drop type. This comes in two types: 

<table>
<tr>
<th>Name</th>
<th>ID</th>
<th>Description</th>
<th>Properties</th>
</tr>
<tr>
<td>Normal</td>
<td><code>dynamictrees:normal</code></td>
<td>A regular drops list, defined by a list of items it can drop, a rarity, and a chance value.</td>
<td>
<table>
<tr>
<th>ID</th>
<th>Type</th>
<th>Default</th> 
</tr>
<tr>
<td><code>items</code></td>
<td>List of item stacks.</td>
<td></td>
</tr>
<tr>
<td><code>rarity</code></td>
<td>Float</td>
<td>1.0</td>
</tr>
<tr>
<td><code>chance</code></td>
<td>Integer</td>
<td>200</td>
</tr>
</table>
</td>
</tr>
<tr>
<td>Weighted</td>
<td><code>dynamictrees:weighted</code></td>
<td>A weighted drops map. Note that the rarity and chance are evenly split among the drops according to their weight.</td>
<td>
<table>
<tr>
<th>ID</th>
<th>Type</th>
<th>Default</th> 
</tr>
<tr>
<td><code>items</code></td>
<td>Map of item registry names to their weight.</td>
<td></td>
</tr>
<tr>
<td><code>rarity</code></td>
<td>Float</td>
<td>1.0</td>
</tr>
<tr>
<td><code>chance</code></td>
<td>Integer</td>
<td>200</td>
</tr>
</table>
</td>
</tr>
</table>

#### Examples
For example, if you wanted to make apple tree leaves drop apples on harvest, you could add the below to the apple tree Json: 

```json
{
  "_comment": "Other Apple species properties here...",
  "drop_creators": [
    "log",
    "stick",
    {
      "name": "normal",
      "properties": {
        "drops": {
          "harvest": {
            "id": "normal",
            "properties": {
              "items": [
                {
                  "id": "apple",
                  "Count": 1
                }
              ]
            }
          }
        }
      }
    }
  ]
}
```

Alternatively, if you wanted the apple tree to have a 1 in 4 chance per apple drop to instead drop a golden apple, you could use a weighted drops list as below: 

```json
{
  "_comment": "Other Apple species properties here...",
  "drop_creators": [
    "log",
    "stick",
    {
      "name": "normal",
      "properties": {
        "drops": {
          "harvest": {
            "id": "weighted",
            "properties": {
              "items": {
                "apple": 3,
                "golden_apple": 1
              },
              "rarity": 0.8
            }
          }
        }
      }
    }
  ]
}
```

### Loot Table
Probably the most customisable drop creator, allowing you to take full advantage of vanilla's drop creator Jsons.