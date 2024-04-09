This page lists all available options.

|Option|Description|
|-|-|
|[`font-name`](#font-name)|Font name|
|[`font-size`](#font-size)|Font size|
|[`text-color`](#text-color)|Text color|
|[`top-offset`](#top-offset)|Offset from the top border in pixels|
|[`left-offset`](#left-offset)|Offset from the left border in pixels|
|[`width`](#width)|Final map width in blocks|
|[`height`](#height)|Final map height in blocks|
|[`dither`](#dither)|Should [dithering](https://en.wikipedia.org/wiki/Dither#Examples_2) be used?|
|[`effect`](#effect)|Effect, see [Effects](https://github.com/JongWasTaken/book2map/wiki/Effects)|

## Text-related

### `font-name`
#### Aliases
Valid aliases are `fontname`, `font` and `f`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`name`|yes|Font Name|
#### Example
`f:Monocraft`

### `font-size`
#### Aliases
Valid aliases are `fontsize`, `size` and `s`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`size`|yes|Size in pixels|
#### Example
`s:28`

### `font-size`
#### Aliases
Valid aliases are `fontsize`, `size` and `s`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`size`|yes|Size in pixels|
#### Example
`s:28`

### `text-color`
#### Aliases
Valid aliases are `textcolor`, `font-color`, `fontcolor`, `color` and `c`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`color`|yes|[Color](https://github.com/JongWasTaken/book2map/wiki/Colors)|
#### Example
`c:green`

## Geometry-related

### `top-offset`
#### Aliases
Valid aliases are `topoffset`, `top` and `t`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`offset`|yes|Offset in pixels|
#### Example
`t:10`

### `left-offset`
#### Aliases
Valid aliases are `leftoffset`, `left` and `l`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`offset`|yes|Offset in pixels|
#### Example
`l:10`

### `width`
> ℹ️ : One block equals 128 pixels!  
#### Aliases
A valid alias is `w`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`width`|yes|Map width in blocks|
#### Example
`w:2`

### `height`
> ℹ️ : One block equals 128 pixels!  
#### Aliases
A valid alias is `h`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`width`|yes|Map height in blocks|
#### Example
`h:2`

## Misc
### `dither`
#### Aliases
A valid alias is `d`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`dither`|yes|`yes` or `no`, `1` or `0` also works|
#### Example
`d:1`

### `effect`
#### Aliases
A valid alias is `e`
#### Arguments
|Argument|Required?|Description|
|-|-|-|
|`effect`|yes|Name of the effect, see [Effects](https://github.com/JongWasTaken/book2map/wiki/Effects)|
|Effect-specific arguments|N/A|All effects have their own arguments, see [Effects](https://github.com/JongWasTaken/book2map/wiki/Effects). Separated with commas.|
#### Example
`e:background-random,red`