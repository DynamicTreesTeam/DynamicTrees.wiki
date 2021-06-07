Dynamic Trees for Minecraft 1.16 adds various tags in order to integrate well with the vanilla tag system and provide new tags that other mods or players can take advantage of. 

Tree pack and add-on developers should note that these are not dynamically generated and must be added manually. A data generator may be added in the future to automate this. 

Note that all branch tags added by Dynamic Trees will have the `dynamictrees` namespace. They will not be added for every reference on this page, but **must** be in code. 

## Blocks
### Branches
- `branches_that_burn` Stores any flammable branches. All entries are added to the vanilla tag `logs_that_burn`. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/branches_that_burn.json)
- `fungus_branches` Stores any branches for the fungus trees. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/fungus_branches.json)
- `branches`. Stores all branches. This should include any custom branch tags, like the `cactus_branches` tag in DT+. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/branches.json)

### Leaves
- `leaves` Stores any dynamic leaves blocks. All entries are added to the vanilla tag `leaves`. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/leaves.json)
- `wart_blocks` Stores any dynamic wart blocks. All entries are added to the vanilla tag `wart_blocks`. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/wart_blocks.json)

### Saplings
- `saplings` Stores any dynamic saplings. All entries are added to the vanilla tag `saplings`. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/saplings.json)
- `fungus_caps` Stores any dynamic fungus caps. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/fungus_caps.json)

### Foliage
`foliage` is a custom tag for identifying foliage like grass that trees should be able to generate through. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/foliage.json)

## Items
### Seeds
- `seeds` Stores any regular tree seeds. All entries are added to the vanilla tag `saplings`. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/items/seeds.json)
- `fungus_caps` Stores any fungus tree seeds. [Base Entries](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/items/fungus_caps.json)

<br><br>
These tags are valid as of `1.16.5-0.10.0-Beta15`. Previous and future versions may differ.