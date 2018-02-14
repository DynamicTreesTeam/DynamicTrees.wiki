<h3>Encoding tree shapes as strings</h3>

<p>
We can devise a simple bytecode "script" for drawing a tree.  The only commands we need are to go forward by a specified amount, turn in 1 of 6 directions, fork a path and return to a previously forked path point.  Fairly uncomplicated.  In my implementation I have decided to use a nybble(4 bits) to hold 16 commands which I've outlined below.
</p>

<table>
<colgroup>
       <col span="1" style="width: 64px;">
       <col span="1" style="width: 128px;">
</colgroup>
<thead><th>Value</th><th>Action</th></thead>
<tr><td>0</td><td>Do Nothing</td></tr>
<tr><td>1</td><td>Go Forward 1</td></tr>
<tr><td>2</td><td>Go Forward 2</td></tr>
<tr><td>3</td><td>Go Forward 3</td></tr>
<tr><td>4</td><td>Go Forward 4</td></tr>
<tr><td>5</td><td>Go Forward 5</td></tr>
<tr><td>6</td><td>Go Forward 6</td></tr>
<tr><td>7</td><td>Go Forward 7</td></tr>
<tr><td>8</td><td>Turn Down</td></tr>
<tr><td>9</td><td>Turn Up</td></tr>
<tr><td>A</td><td>Turn North</td></tr>
<tr><td>B</td><td>Turn South</td></tr>
<tr><td>C</td><td>Turn West</td></tr>
<tr><td>D</td><td>Turn East</td></tr>
<tr><td>E</td><td>Fork</td></tr>
<tr><td>F</td><td>Return to Fork</tr>
</table>

<p>
Being able to represent 2 commands per byte is pretty tidy. If we happen to have an odd number of commands the last nybble can be 0 without affecting the output.  The turn command directions are ordered per the Minecraft standard.  When the interpreter runs out of commands or a return to fork command is issued when there are no forks on the stack the script is complete.  The code could be represented in hexidecimal but in an attempt to compress the string for convenience we will base64 encode the string, padding it with zeros to make it fit the encoding scheme.  By encoding it with base64 we can ensure it's portability as an easily copyable/pastable string.  Below is an example script and it's base64 encoding.
</p>

<table>
<thead><th>Hex</th><th>Description</th><th>Base64</th></thead>
<tr><td>4</td><td>Go 4</td><td rowspan="6">TqKR</td></tr>
<tr><td>E</td><td>Fork</td></tr>
<tr><td>A</td><td>Turn North</td></tr>
<tr><td>2</td><td>Go 2</td></tr>
<tr><td>9</td><td>Turn Up</td></tr>
<tr><td>1</td><td>Go 1</td></tr>
<tr><td>F</td><td>Return to Fork</td><td rowspan="6">8tKR</td></tr>
<tr><td>2</td><td>Go 2</td></tr>
<tr><td>D</td><td>Turn East</td></tr>
<tr><td>2</td><td>Go 2</td></tr>
<tr><td>9</td><td>Turn Up</td></tr>
<tr><td>1</td><td>Go 1</td></tr>
</table>
<br/>
<i>The Hexidecimal number 4EA291F2D291 can be base64 encoded to "TqKR8tKR". Each 6 hex digits become 4 base64 characters.</i>

<p>
I've taken to calling these base64 encoded models "JoCodes".  Because of the way the trees grow the encoded string normally starts with "Jo".
These JoCodes are the strings we store in the database to be selected and drawn during worldgen.  We only need to make a sizable number of these codes that represent variations in tree structures with differing bounding radii.  We need many so the repeating structures are less noticable. We'll also rotate the trees in different directions to increase the look of natural variation.
</p>

<h3>Producing tree codes</h3>
<p>
All we should need to do to produce the models is create approximated cylindrical growing chambers with opaque block walls in the game and let the trees grow.  Once the tree has depleted the fertility of the root node the model code can be derived from the tree shape and stored in a look up table along with the radius of the grow chamber for later use by world generation.  This process can be automated through a block I've created in the mod for creative mode only called the "dendrocoil".  This block is usable with computercraft to script advanced features like rapidly growing trees, pulling JoCodes, planting saplings, etc.  This has a huge advantage over hand creating the models and their codes.
</p>

<div class="round"><table>
<thead><th>Denrocoil</th></thead>
<tr><td><img src="dendrocoil.png"/></td></tr>
<tr><td><img src="dendrocoil-network.png"/></td></tr>
</table></div>
<br/>
<i>The creative only dendrocoil block for automated tree manipulation.</i><br/>
<br/>

<p>
I created a set of 7 growing chambers in creative mode, one for each radius size.  Each chamber features a dendrocoil at it's center and a touch screen activated program for automating growth.  The computercraft program pulses a grow signal to the entire chamber to force it to grow many times faster than normal.  When the program detects that the soil fertility is zero it then reads the tree's JoCode and sends it to my webserver where it is stored in a database.  Once the code is safely stored away the tree is killed and a new one planted with full fertility and the process repeats.
My goal was to have 16 variations for each radius of each tree species for worldgen.
</p>

<div class="round"><table>
<thead><th>Growing Chambers</th></thead>
<tr><td>
<a href="chambers1.png"><img src="chambers1thumb.png"/></a>
<a href="chambers2.png"><img src="chambers2thumb.png"/></a>
</td></tr>
</table></div>
<br/>
<i>My solution for automating tree growth.</i><br/>
<br/>

Note that in the pictures above the sides of the chambers are solid blocks so that the only light available to the tree is from directly above.
