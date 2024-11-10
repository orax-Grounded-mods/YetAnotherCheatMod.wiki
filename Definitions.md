# Mod_Options

## default


```lua
Mod_Options_Item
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

# Mod_Options_Cache

## FindAllOf


```lua
fun(shortClassName: string):UObject[]?
```

Find all non-default instances of the supplied class name.

## FindFirstOf


```lua
fun(shortClassName: string):UObject
```

Find the first non-default instance of the supplied class name.

## StaticFindObject


```lua
fun(objectName: string):UObject
```


---

# Mod_Options_Item

## [integer]


```lua
table
```

Indexed tables that contain property values.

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

## n


```lua
number
```

This field is set automatically.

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

# Mod_Options_Module

## ADD


```lua
function Mod_Options_Module.ADD(number: number|function)
  -> number
```

Add (+).

## CALL


```lua
function Mod_Options_Module.CALL(func: any, ...any)
  -> function
```

## CALL_EACH


```lua
function Mod_Options_Module.CALL_EACH(...any)
  -> any
```

## DIV


```lua
function Mod_Options_Module.DIV(number: number|function)
  -> number
```

Divide (/).

## FDIV


```lua
function Mod_Options_Module.FDIV(number: number|function)
  -> number
```

Floor divide (//).

## IMPORT_TEXT


```lua
function Mod_Options_Module.IMPORT_TEXT(text: string)
  -> any
```

This function calls [ImportText](lua://Property.ImportText).
It can be used to modify the property type "MapProperty".

## LOAD


```lua
function Mod_Options_Module.LOAD(chunk: string, chunkname: any)
  -> any
```

Loads a chunk.

## MULT


```lua
function Mod_Options_Module.MULT(number: number|function)
  -> number
```

Multiply (*).

## SUB


```lua
function Mod_Options_Module.SUB(number: number|function)
  -> number
```

Subtract (-).

