# Reselect Manual (draft 1)

## Target audience and Required knowledge

This manual is aimed at resource pack creators.
It assumes that the basic concepts of resource packs such as
identifiers, namespaces, overriding and how identifiers map to paths
are already understood.

## Structure of a resource pack utilizing Reselect

The reselect mod defines two kinds of files: `.reselect` files
and the special file `reselect:reselect.json`.

`reselect:reselect.json`, like `minecraft:sounds.json`, is merged with
the same file from packs below instead of overriding them. This file
is used mainly by mods which use reselect as a library and is
sometimes used also by resource pack creators for more advanced
features that we will cover later in this manual.

Reselect does not define any `.reselect` file; instead those files
are defined by the mods which make use of Reselect. For information on
the specifics of which files are defined, how they are used and which
special functions are available in them consult the documentation
of the mod your resource pack is targeted to.

For the purposes of this manual we will use the Varied Mob Texture mod
as a target mod; but the concepts that we will use for this mod will
also apply for most other reselect based mods.

The Varied Mob Texture mod is used to dynamically determine which 
texture to use for each entity, based on their characteristics such
as age, position, custom name, their current biome, etc.

## The Reselect Language

The Reselect Language is a simplified programming language created
with the main purpose of being easy to use for people without much
prior tecnical knowledge while still allowing the expression of 
advanced concepts.

A Reselect script basically is a "function", as it takes some
information as input, and produces other information as an output.

For example the Reselect scripts used in the Varied Mod Textures mod
take information about an entity and produce an identifier. The Varied 
Mob Textures mod uses these scripts by invoking them each frame to 
determine which texture should be used for each entity.

### A simple script

Let's create a very simple script. The goal of this script is to
instruct the Varied Mod Texture mod to replace the zombies texture
with steve's texture

```reselect
"minecraft:textures/entity/steve.png"
```

This is a trivial script, as it completely ignores all input
and immediately produces an output, in this case our output
is the identifier for steve's texture.

This file now has to be located at `vmt:zombie` (note that references
to `.reselect` files always omit the extension, so the file actually is
`vmt:zombie.reselect`)

### Making use of our input

The previous script is quite useless since it is as good as simply
overriding the zombie's texture with steve's. Our next script will
instead do the following: if the zombie's custom name is Steve then
we want to use steve's texture, but, if it is not, we simply want to
leave the texture as is.

To do this we need to use the `if then else` expression, it looks
like this

```reselect
if <condition> then
    <option1>
else
    <option2>
end
```

Thanks to this construct, `<option1>` will be selected when
`<condition>` is true, `<option2>` will be used when it is false.
Our options are `minecraft:textures/entity/steve.png` and
`minecraft:textures/entity/zombie/zombie.png` so we put them in.

```reselect
if <condition> then
    "minecraft:textures/entity/steve.png"
else
    "minecraft:textures/entity/zombie/zombie.png"
end
```

Now we have to fill in the condition, to do this we need to know how
to use the input the Varied Mob Textures mod is going to give us.

Out input is the variable `zombie` and we want to get the custom name
from it, which is done like this: `zombie.name`

The next step is checking if the name is Steve or not, we can do that
with the equality operator `==` (note that there are 2 `=`, only one
won't work) which will evaluate to true when the right hand side and 
the left hand side are equal.

Putting everything together we get this.


```reselect
if zombie.name == "Steve" then
    "minecraft:textures/entity/steve.png"
else
    "minecraft:textures/entity/zombie.png"
end
```

Note that out script has a little issue: We want out pack to behave as
if it wasn't there when the zombie's custom name is not Steve. Which is
what we get when we are the only pack loaded, but when there are other
packs, the result will be the zombie texture even if other packs would
have changed it.

The solution is quite simple, we have to use the `super` expression
instead of specifing the texture of the directly zombie.
The `super` expression does exactly what we want, it delegates the job
of deciding what the result should be to the pack below, or to use the
default behaviour if there are no packs below ours.

```reselect
if zombie.name == "Steve" then
    "minecraft:textures/entity/steve.png"
else
    super
end
```

Thanks to this change to the script script our pack will be better
citizen in the world of resource packs.

### Even more conditions

Now that out script can use Steve's texture when it's name Steve, we
can expand it to use Alex's texture when it's name is Alex. The first
approach, using what we learned untill now may look like this:

```reselect
if zombie.name == "Steve" then
    "minecraft:textures/entity/steve.png"
else
    if zombie.name == "Alex" then
        "minecraft:textures/entity/alex.png"
    else
        super
    end
end
```

This script is going to work fine and do exactly what we wanted, but
there is already a lot of clutter, if we wanted to have 10 options
out script would quickly become a mess of nested `if then else`
expressions. But since having many options is a common occurence, there
is a special syntax for it: `elseif`. This is how our script looks
using the `elseif` syntax.

```reselect
if zombie.name == "Steve" then
    "minecraft:textures/entity/steve.png"
elseif zombie.name == "Alex" then
    "minecraft:textures/entity/alex.png"
else
    super
end
```

There is no limit to how many `elseif` can be used, let's add an option
so zombie named Dry look like husks

```reselect
if zombie.name == "Steve" then
    "minecraft:textures/entity/steve.png"
elseif zombie.name == "Alex" then
    "minecraft:textures/entity/alex.png"
elseif zombie.name == "Dry" then
    "minecraft:textures/entity/zombie/husk.png"
else
    super
end
```

### Case trouble

The script we build until now has another issue you may have noticed,
if the zombie is named "steve" or "sTeve" instead of "Steve" it doesn't
work! We want it to work no matter what weird casing the user decides to
use, but we can't add an option for every possible case, we have to use
another approach, we have to eliminate the casing from the name.

To do this we can use a function, it takes a string which may contain
uppercase characters, and returns one with uppercase characters
convereted to their lowercase counterpart. The function we need is
called `lowercase` and we can use like this: `lowercase(zombie.name)`
or we can use it like this `zombie.name.lowercase`. Both syntaxes are
interchangable and you can use the one you prefer.

A little note, the same applies to `zombie.name` which can also be
written as `name(zombie)`, try to use the one which is easier to read!

```reselect
if lowercase(zombie.name) == "Steve" then
    "minecraft:textures/entity/steve.png"
elseif lowercase(zombie.name) == "Alex" then
    "minecraft:textures/entity/alex.png"
elseif lowercase(zombie.name) == "Dry" then
    "minecraft:textures/entity/zombie/husk.png"
else
    super
end
```

There we go, our new script now works with all possible casing the
player may wish to use.

### Don't repeat yourself!

You may be wondering, is there a way to not write the same thing over
and over again? The answer is yes, it's the `let` expression.
It allows you to define shortands for longer expressions,
here is how you may use it in the previous script.

```reselect
let
    name := lowercase(zombie.name)
in
    if name == "Steve" then
        "minecraft:textures/entity/steve.png"
    elseif name == "Alex" then
        "minecraft:textures/entity/alex.png"
    elseif name == "Dry" then
        "minecraft:textures/entity/zombie/husk.png"
    else
        super
    end
end
```

... unfinished ...
