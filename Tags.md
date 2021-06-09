Dynamic Trees for Minecraft 1.16 adds various tags in order to integrate well with the vanilla tag system and provide new tags that other mods or players can take advantage of. 

Tree pack and add-on developers should note that these are not dynamically generated and must be added manually. A data generator may be added in the future to automate this. Also note that all tags added by Dynamic Trees will have the `dynamictrees` namespace. They will not be added for every reference on this page, but **must** be in code. 

In the below tag tables, the tag name is the raw name of the tag. The use describes what it holds and, if necessary, how it should be used. Some tags will have a vanilla equivalent, which means that all items/blocks with this tag will also have the vanilla equivalent assigned automatically. The base entries column provides a link to the tag file in base DT. 

## Blocks
<table>
<tr>
<th>Tag Name</th>
<th>Namespace</th>
<th>Use</th>
<th>Vanilla Equivalent</th>
<th>Base Entries</th>
</tr>
<tr>
<td><code>branches_that_burn</code></td>
<th><code>dynamictrees</code></th>
<td>Stores any flammable branches.</td>
<td><code>logs_that_burn</code></td>
<td><a href="https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/branches_that_burn.json">branches_that_burn.json</a></td>
</tr>
<tr>
<td><code>fungus_branches</code></td>
<th><code>dynamictrees</code></th>
<td>Stores any branches for the fungus trees.</td>
<td></td>
<td><a href="https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/fungus_branches.json">fungus_branches.json</a></td>
</tr>
<tr>
<td><code>branches</code></td>
<th><code>dynamictrees</code></th>
<td>Stores all branches. This should include any custom branch tags.</td>
<td><code>logs</code></td>
<td><a href="https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/branches.json">branches.json</a></td>
</tr>
<tr>
<td><code>leaves</code></td>
<th><code>minecraft</code></th>
<td>Stores any dynamic leaves blocks.</td>
<td><code>leaves</code></td>
<td><a href="https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/leaves.json">leaves.json</a></td>
</tr>
<tr>
<td><code>wart_blocks</code></td>
<th><code>minecraft</code></th>
<td>Stores any dynamic wart blocks.</td>
<td><code>wart_blocks</code></td>
<td><a href="https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/wart_blocks.json">wart_blocks.json</a></td>
</tr>
<tr>
<td><code>saplings</code></td>
<th><code>minecraft</code></th>
<td>Stores any dynamic sapling blocks.</td>
<td><code>saplings</code></td>
<td><a href="https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/saplings.json">saplings.json</a></td>
</tr>
<tr>
<td><code>fungus_caps</code></td>
<th><code>dynamictrees</code></th>
<td>Stores any dynamic fungus caps.</td>
<td></td>
<td><a href="https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/fungus_caps.json">fungus_caps.json</a></td>
</tr>
</table>

### Foliage
`dynamictrees:foliage` is a custom tag for identifying foliage like grass that trees should be able to generate through. The base entries can be found [here](https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/blocks/foliage.json).

## Items
<table>
<tr>
<th>Tag Name</th>
<th>Namespace</th>
<th>Use</th>
<th>Vanilla Equivalent</th>
<th>Base Entries</th>
</tr>
<tr>
<td><code>seeds</code></td>
<th><code>dynamictrees</code></th>
<td>Stores any regular tree seeds.</td>
<td><code>saplings</code></td>
<td><a href="https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/items/seeds.json">seeds.json</a></td>
</tr>
<tr>
<td><code>fungus_caps</code></td>
<th><code>dynamictrees</code></th>
<td>Stores any fungus tree seeds.</td>
<td></td>
<td><a href="https://github.com/ferreusveritas/DynamicTrees/blob/1.16.5/src/main/resources/data/dynamictrees/tags/items/fungus_caps.json">fungus_caps.json</a></td>
</tr>
</table>

<br><br>
These tags are valid as of `1.16.5-0.10.0-Beta15`. Previous and future versions may differ.