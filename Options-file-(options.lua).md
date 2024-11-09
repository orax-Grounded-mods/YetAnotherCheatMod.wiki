Each options file must return a [Mod_Options](#Mod_Options) table.

The _items_ are grouped in a table in the options file. They contain information about which object instances to search for and which values to modify.

Comments with an @ are special comments used by [Lua Language Server](https://luals.github.io/).

# Example of an options file
```lua
---@diagnostic disable: missing-fields -- This is a special comment used by Lua Language Server.

-- It imports the required functions.
local M = require("lua-mods-libs.options_module")

-- We will be able to use `items` instead of `M.item`. It is just a "sugar syntax".
local items = M.items

-- Default parameters for each item.
local default = { ---@type Mod_Options_Params
    -- The list of functions that are called before the property value changes.
    pre = {
        -- This function will check validity of each property.
        M.pre.checkPropertyValidity(),
    },

    -- The list of functions that are called after the property value changes.
    post = {
        -- This function will check that value change was successful for each property.
        -- The parameter (0.01) is the error threshold.
        M.post.checkPropertyValueChange(0.01),
    },

    -- Reapply changes when you restart the mod?
    reapplyOnModRestart = false,

    -- Minimum number of instances to find.
    minNumberOfInstancesToFind = 1,

    -- Epsilon is used to determine whether two numbers are almost equal
    -- in the following calculation: math.abs(x - y) < epsilon.
    -- If the property value in the game is almost equal (≈) to the property value
    -- in the option file, then the property value in game remains unchanged.
    epsilon = 0.01
}

-- The insert function will insert the table in the items table.
items:insert(
-- This table is of type: Mod_Options_Params.
    {
        -- An identifier. This is useful for logging.
        id = "EXAMPLE_SurvivalPlayerCharacter",

        -- The name of the class from which instances must inherit.
        className = "/Script/Maine.SurvivalPlayerCharacter",

        -- The short name of the class.
        -- See: "FindAllOf" function in the UE4SS documentation.
        shortClassName = "SurvivalPlayerCharacter",

        -- Get all instances of an item in the options file.
        -- See: "FindAllOf" function in the UE4SS documentation.
        instances = M.instances.getAllInstances(),

        -- Reapply changes when you restart the mod?
        -- Note that, for this item, the above default value (false)
        -- will be replaced by this new value (true).
        reapplyOnModRestart = true,
    },
    -- In this table, there are the properties to modify and there corresponding new value.
    {
        -- For each player, the "JumpMaxCount" property value will be set to 10
        -- and "InteractTraceLength" will be set to 300.
        -- /!\ But this may not work in multiplayer, this is just an example! /!\
        JumpMaxCount = 10,
        InteractTraceLength = 300,
    } --[[@as ASurvivalPlayerCharacter]]
)

-- Returns a table.
return { ---@type Mod_Options
    -- Adds the items.
    items = items,

    -- Adds the default parameters.
    default = default,

    -- Adds the loader.
    -- This means that configuration file will be processed if PlayerController exists (when a game save is loaded)
    -- or on PlayerController:ClientRestart (this happens, for example, after you revive).
    loader = M.loaders._ifPCExists_or_onPCRestart()
}
```

# Mod_Options

## default


```lua
Mod_Options_Params
```

Default parameters.

## file


```lua
string
```

This field is set automatically.

## items


```lua
Mod_Options_Item[]
```

## loader


```lua
(fun(func: function):any)?
```

## path


```lua
string
```

This field is set automatically.


---

# Mod_Options_Item

## [integer]


```lua
table
```

Note: this field represents the table indexes.


## params


```lua
Mod_Options_Params
```

Note: this field does not exist in the options file. It will be added by the Lua script.


---

# Mod_Options_Params

## className


```lua
string
```

The class name.

## enabled


```lua
boolean
```

Is this item enabled?

## epsilon


```lua
number
```

Epsilon is used to determine whether two numbers are almost equal in the following calculation: `math.abs(x - y) < epsilon.`

## filters


```lua
table<integer, fun(instance: UObject, item: Mod_Options_Item):boolean>
```

## id


```lua
string
```

This field is set automatically.

## instances


```lua
fun():UObject[]
```

The list of the instances found.

## logLevel


```lua
_LogLevel|false
```

The logging level.

## logLevelForFatalError


```lua
_LogLevel|false
```

The minimum logging level for fatal errors.

## minNumberOfInstancesToFind


```lua
number
```

Minimum number of instances to find.

## post


```lua
table<integer, fun(instance: UObject, property: string, value: any, item: Mod_Options_Item):any>
```

The list of functions that are called after the property value changes.

## pre


```lua
table<integer, fun(instance: UObject, property: string, value: any, item: Mod_Options_Item):any>
```

The list of functions that are called before the property value changes.

## reapplyOnModRestart


```lua
boolean
```

Reapply changes when you restart the mod?

## shortClassName


```lua
string
```

The short class name.

## target


```lua
string|fun(instance: UObject, ...any):UObject
```

The target instance.

## targetVars


```lua
table<string, any>
```

The list of target variables.

## updateNewObjects


```lua
boolean
```

Will new object instances be updated/patched?


---
