# THIS DRAFT IS OUTDATED

# Target audience and Required knowledge

The target audience for this manual are resource pack creators.
This manual assumes that the reader in already familiar with the basic
concepts of resource packs like identifiers, namespaces, overriding and
how identifiers map to paths.

# Structure of a resource pack utilizing Reselect

The reselect mod defines two kinds of files: `.reselect` files
and the special file `reselect:reselect.json`.

`reselect:reselect.json`, like `minecraft:sounds.json`, is merged with
the same file from packs below instead of overriding them.
Mods which use reselect and sometimes resource pack creators use this
to access more advanced features of the reselect mod.

Reselect does not define any `.reselect` file, instead mods which make
use of reselect define the `.reselect` files they are going to need. 
Information about which files a pack can override, how they are used and
which special functions are available, you must consult the
documentation of the mod your pack targets.

For the purposes of this manual, we will use the Varied Mob Texture mod
as a target mod. The concepts that we will use for this mod will also
apply for most other reselect based mods.

The Varied Mob Texture uses reselect to dynamically determine which
texture to use for each entity, based on their characteristics such
as age, position, custom name, their current biome, etc.

# The Reselect Language

The Reselect Language is a simplified programming language created
with the main purpose of being easy to use for people without much
prior technical knowledge while still allowing the expression of
advanced concepts.

A Reselect script basically is a "function", as it takes some
information as input, and produces other information as an output.

For example the Reselect scripts used in the Varied Mob Textures mod
take information about an entity and produce an identifier. The Varied
Mob Textures mod uses these scripts by invoking them each frame to
determine which texture should be used for each entity.

## A simple script

Let's create a very simple script. The goal of this script is to
instruct the Varied Mod Texture mod to replace the zombies texture
with Steve's texture.

```reselect
"minecraft:textures/entity/steve.png"
```

This is a trivial script, as it completely ignores all input
and immediately produces an output, in this case our output
is the identifier for Steve's texture.

This file now has to be located at `vmt:zombie` (note that references
to `.reselect` files always omit the extension, so the file actually is
`vmt:zombie.reselect`)

## Making use of our input

The previous script is quite useless since it is as good as simply
overriding the zombie's texture with Steve's. Our next script will
instead do the following: use Steve's texture when the zombie name is
Steve, or leave everything as normal whet it is not.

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
`minecraft:textures/entity/zombie/zombie.png`, so we put them in.

```reselect
if <condition> then
    "minecraft:textures/entity/steve.png"
else
    "minecraft:textures/entity/zombie/zombie.png"
end
```

Now we have to fill in the condition, to do this we need to know how
to use the input the Varied Mob Textures mod is going to give us.

Out input is the variable `zombie`, and we want to get the custom name
from it, which is done like this: `zombie.name`

The next step is checking if the name is Steve or not. To do that
we will use the equality operator `==` (note that there are 2 `=`, only
one won't work). The equality operator will evaluate to true when the
right-hand side, and the left-hand side are equal.

Putting everything together we get this.

```reselect
if zombie.name == "Steve" then
    "minecraft:textures/entity/steve.png"
else
    "minecraft:textures/entity/zombie.png"
end
```

Note that out script has a little issue: We want our pack to behave as
if it wasn't there when the zombie's custom name is not Steve. Which is
what we get when we are the only pack loaded, but when there are other
packs, the result will be the zombie texture even if other packs had
changed it.

The solution is quite simple, we have to use the `super` expression
instead of directly specifying the texture of the zombie.
The `super` expression does exactly what we want. It delegates the job
of deciding what the result should be to the pack below, or to use the
default behaviour if there are no packs below ours.

```reselect
if zombie.name == "Steve" then
    "minecraft:textures/entity/steve.png"
else
    super
end
```

Thanks to this change to the script our pack will be better citizen in
the world of resource packs.

## Even more conditions

Now that out script can use Steve's texture when it's name Steve, we
can expand it to use Alex's texture when its name is Alex. The first
approach, using what we learned until now may look like this:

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


This script is going to work fine and do exactly what we wanted at the
cost of clutter. Fortunately since having many options is common, there
is a special syntax to avoid nesting too many `if then else`s.
The syntax for it is `elseif`, this is how our script will look with it:

```reselect
if zombie.name == "Steve" then
    "minecraft:textures/entity/steve.png"
elseif zombie.name == "Alex" then
    "minecraft:textures/entity/alex.png"
else
    super
end
```

The `elseif` allows to have as many options as one needs.
Let's add another option: a zombie named Dry will look like a husk.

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

## Functions

A function is an operator that returns specific inputs and returns specific outputs. Functions can be defined by both scripts and by the mod. The `name` function that was called in the previous examples is a function that is defined by the Varied Mob Textures mod. To define a function in a script, you can use the syntax:
```reselect
let f(a) = a * a in
[whatever your script is]
end
```
This function takes in a number input (the parameter) and squares it. Note that the script will be invalid if you try to give this function an input which is not a number. Functions can be defined to have multiple parameters. We can define as such:
```reselect
let f(a, b, c) = [something] in
[whatever your script is]
end
```

In a script, a function can be called in two ways.
First, we can call it like we called `zombie.name`, or, more generally, `parameter.function` For our example function that we defined above, we could call `x.f` to make the function apply to the number 5.
Second, we can call it like so: `f(x)` - this does the same thing

Function outputs can also be used as parameters for functions. If we have a function `f` that takes one parameter, and a function `g` that takes a parameter of the same type that `f` outputs, then we can call `f` on a variable `a` then call `g` on the output of `f` as such: `g(f(a))`
We can also call this using the `parameter.function` syntax applied twice: `a.f.g`

These methods of calling functions can be combined if you wish. As an example, the syntax: `a.f(1, 2).g(“xyz”)` will call the function `f` on the parameters 1, 2, and `a`, then pass the output as a parameter to `g` along with another parameter, the string “xyz”. An identical statement is: `g(f(a, 1, 2), “xyz”)`

An important note with the `parameter.function` syntax: the parameter that is passed must be a name of a variable - `5.f`, `"xyz".f`, and `true.f` are all invalid because they do not pass a variable into the function. Even though `true` may look like a name, it is in fact a boolean constant. It would also be invalid to name a variable `true` for the same reason.

## Case trouble

The script we build until now has another issue you may have noticed,
if the zombie's name is "stEve" instead of "Steve" it doesn't work!
We want it to work no matter what weird casing the user decides to
use, but we can't add an option for every possible case! We have to use
another approach, we have to eliminate the casing from the name.

To do this we can use a function, it takes a string which may contain
uppercase characters, and returns one with uppercase characters
converted to their lowercase counterpart. The function we need is
`lowercase`, and we can use like this: `lowercase(zombie.name)` or we
can use it like this `zombie.name.lowercase`.

A little note, the same applies to `zombie.name` which can also be
written as `name(zombie)`, try to use the one which is easier to read!

```reselect
if lowercase(zombie.name) == "steve" then
    "minecraft:textures/entity/steve.png"
elseif lowercase(zombie.name) == "alex" then
    "minecraft:textures/entity/alex.png"
elseif lowercase(zombie.name) == "dry" then
    "minecraft:textures/entity/zombie/husk.png"
else
    super
end
```

Our new script now works with all possible casing the player may wish to
use.

## Don't repeat yourself!

... this section is unfinished ...

You may be wondering, is there a way to not write the same thing over
and over again? The answer is yes, it's the `let` expression.
It allows you to define shorthand terms for longer expressions,
here is how you may use it in the previous script.

```reselect
let
    name := lowercase(zombie.name)
in
    if name == "steve" then
        "minecraft:textures/entity/steve.png"
    elseif name == "alex" then
        "minecraft:textures/entity/alex.png"
    elseif name == "dry" then
        "minecraft:textures/entity/zombie/husk.png"
    else
        super
    end
end
```

... unfinished ...
