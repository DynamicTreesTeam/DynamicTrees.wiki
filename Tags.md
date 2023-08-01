Dynamic Trees for Minecraft 1.16 adds various tags in order to integrate well with the vanilla tag system and provide new tags that other mods or players can take advantage of. 

Tree pack and add-on developers should note that these are not dynamically generated and must be added manually. A data generator may be added in the future to automate this. 

In the below tag tables, the tag name is the raw name of the tag. The use describes what it holds and, if necessary, how it should be used. Some tags will have a vanilla equivalent, which means that all items/blocks with this tag will also have the vanilla equivalent assigned automatically. The base entries column provides a link to the tag file in base DT. 

## Blocks
<table>
<tr>
<th>Tag Name</th>
<th>Use</th>
<th>Vanilla Equivalent</th>
<th>Base Entries</th>
</tr>
<tr>
<td><code>dynamictrees:branches_that_burn</code></td>
<td>Stores any flammable branches.</td>
<td><code>logs_that_burn</code></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/blocks/branches_that_burn.json">branches_that_burn.json</a></td>
</tr>
<tr>
<td><code>dynamictrees:fungus_branches</code></td>
<td>Stores any branches for the fungus trees.</td>
<td></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/blocks/fungus_branches.json">fungus_branches.json</a></td>
</tr>
<tr>
<td><code>dynamictrees:branches</code></td>
<td>Stores all branches. This should include any custom branch tags.</td>
<td><code>logs</code></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/blocks/branches.json">branches.json</a></td>
</tr>
<tr>
<td><code>dynamictrees:leaves</code></td>
<td>Stores any dynamic leaves blocks.</td>
<td><code>leaves</code></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/blocks/leaves.json">leaves.json</a></td>
</tr>
<tr>
<td><code>dynamictrees:wart_blocks</code></td>
<td>Stores any dynamic wart blocks.</td>
<td><code>wart_blocks</code></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/blocks/wart_blocks.json">wart_blocks.json</a></td>
</tr>
<tr>
<td><code>dynamictrees:saplings</code></td>
<td>Stores any dynamic sapling blocks.</td>
<td><code>saplings</code></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/blocks/saplings.json">saplings.json</a></td>
</tr>
<tr>
<td><code>dynamictrees:fungus_caps</code></td>
<td>Stores any dynamic fungus caps.</td>
<td></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/blocks/fungus_caps.json">fungus_caps.json</a></td>
</tr>
<tr>
<td><code>dynamictrees:foliage</code></td>
<td>Grass/flowers/etc that trees can replace during generation.</td>
<td></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/blob/release/1.18.2/src/generated/resources/data/dynamictrees/tags/blocks/foliage.json">foliage.json</a></td>
</tr>
</table>

### Foliage
`dynamictrees:foliage` is a custom tag for identifying foliage like grass that trees should be able to generate through. The base entries can be found [here](https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/blocks/foliage.json).

## Items
<table>
<tr>
<th>Tag Name</th>
<th>Use</th>
<th>Vanilla Equivalent</th>
<th>Base Entries</th>
</tr>
<tr>
<td><code>dynamictrees:seeds</code></td>
<td>Stores any regular tree seeds.</td>
<td><code>saplings</code></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/items/seeds.json">seeds.json</a></td>
</tr>
<tr>
<td><code>dynamictrees:fungus_caps</code></td>
<td>Stores any fungus tree seeds.</td>
<td></td>
<td><a href="https://github.com/DynamicTreesTeam/DynamicTrees/tree/release/1.18.2/src/generated/resources/data/dynamictrees/tags/items/fungus_caps.json">fungus_caps.json</a></td>
</tr>
</table>

<br><br>
These tags are valid as of `1.16.5-0.10.0-Beta16`. Previous and future versions may differ.