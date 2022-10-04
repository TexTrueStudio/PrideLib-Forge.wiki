## English:

### Adding Flags
Flags are json files located at `assets/[namespace]/flags/[name].json`. The namespace is unimportant, the name of the file is its ID, and only one of each ID will be loaded. Flags have a shape (which if omitted will default to `pride:horizontal_stripes`) and a set of colors. The following example is the trans flag.
```json
{
	"shape": "horizontal_stripes",
	"colors": [
		"#55cdfc",
		"#f7a8b8",
		"#ffffff",
		"#f7a8b8",
		"#55cdfc"
	]
}
```

### Configuring Flags
Sometimes you don't actually want all of the available flags to be used in game. In this scenario, you'd use a flag configuration file. These are located in 2 different places, either `assets/flagslib/flags.json` for resource packs, or `config/flagslib.json` for a config file. Config files have a higher priority than resource pack ones. They use the same format, but the scenario where you might use one over the other may vary. Here is an example limiting available flags to only the trans flag, even if other flags are registered.
```json
{
	"flags": [
		"transgender"
	]
}
```

## Default Flags
In order to provide a small amount of structure, Here's a [sample resource package](https://github.com/TexTrueStudio/PrideLib-Forge/releases/tag/example-pack).

| ID | Description |
| --- | --- |
| `asexual` | Asexual pride |
| `bisexual` | Bisexual pride |
| `intersex` | Intersex pride |
| `lesbian` | Lesbian pride |
| `nonbinary` | Non-binary pride |
| `pansexual` | Pansexual pride |
| `rainbow` | Rainbow/queer/gay/umbrella pride |
| `transgender` | Transgender pride |

## Using in Code
Flags can be obtained from the class `FlagsLibFlags`, it also provides helper methods for selecting a random flag. The returned `FlagsLibFlag` type also offers a `render` method for quick 2D rendering in a GUI or similar. For more complex usage, you can retrieve the raw data. **Note that if no flags are available for whatever reason, getRandomFlag will return `null`**.

Since you may particularly want to make use of this library during Pride Month (i.e. June), there is also a utility method offered in `FlagsLibFlags`: `isPrideMonth`. This also checks for a system property, `everyMonthIsPrideMonth`, which if it is set to `true` the method will always return `true`. You can do this by adding this to your JVM arguments: `-DeveryMonthIsPrideMonth=true`

## Built-in Flag Shapes
The following flag shapes are built-in to FlagsLib. Any mod can contribute additional shapes by registering them with `FlagsLibFlagShapes`.

## horizontal_stripes
A basic flag consisting of an arbitrary number of equally-sized colored stripes. Each color is a stripe. The first color is the top stripe, the last is the bottom stripe.

You can accomplish non-equally-sized stripes by repeating the same color multiple times.

Examples: rainbow flag, trans flag, pan flag, nonbinary flag, many more

## vertical_stripes
A basic flag consisting of an arbitrary number of equally-sized colored stripes. Each color is a stripe. The first color is the left stripe, the last is the right stripe.

You can accomplish non-equally-sized stripes by repeating the same color multiple times.

Examples: androgynous flag (not built-in)

## circle
A flag with a solid background and a hollow circle in the foreground. The first color is the background, the second color is the color of the circle. Additional colors are ignored.

Examples: intersex flag

***

## 简体中文 (Simplified Chinese):

### 添加旗帜
旗帜是json文件，位于`assets/[命名空间]/flags/[名称].json`。命名空间并不重要，文件的名字是它的ID，每个ID只有一个会被加载。旗帜有一个形状（如果省略将默认为`pride:horizontal_stripes`）和一组颜色。下面的例子是trans旗帜。
```json
{
	"shape": "horizontal_stripes",
	"colors": [
		"#55cdfc",
		"#f7a8b8",
		"#ffffff",
		"#f7a8b8",
		"#55cdfc"
	]
}
```

### 配置旗帜
有时你实际上并不希望在游戏中使用所有可用的旗帜。在这种情况下，你会使用一个旗帜配置文件。这些文件位于两个不同的地方，要么是`assets/flagslib/flags.json`用于资源包，要么是`config/flagslib.json`用于配置文件。配置文件比资源包文件有更高的优先权。它们使用相同的格式，但你可能使用一个而不是另一个的情况可能有所不同。下面是一个限制可用旗帜的例子，只有trans旗帜，即使其他旗帜已经注册。
```json
{
	"flags": [
		"transgender"
	]
}
```

## 默认旗帜
为了提供少量的结构，这有一个[示例资源包](https://github.com/TexTrueStudio/PrideLib-Forge/releases/tag/example-pack)。

| ID | 描述 |
| --- | --- |
| `asexual` | 无性恋者的骄傲 |
| `bisexual` | 双性恋的骄傲 |
| `intersex` | 双性人的骄傲 |
| `lesbian` | 女同性恋者的骄傲 |
| `nonbinary` | 非二元性別者的骄傲 |
| `pansexual` | 泛性人的骄傲 |
| `rainbow` | 彩虹/异性恋/同性恋/伞状物的骄傲 |
| `transgender` | 变性人的骄傲 |

## 在代码中使用
旗帜可以从`FlagsLibFlags`类中获得，它还提供了选择随机旗帜的辅助方法。返回的`FlagsLibFlag'类型还提供了一个`render'方法，用于在GUI或类似的地方快速进行2D渲染。对于更复杂的用法，你可以检索原始数据。**注意，如果由于某种原因没有可用的旗帜，getRandomFlag将返回`null`**。

由于你可能特别想在骄傲月（即6月）期间使用这个库，在`PrideFlags`中还提供了一个实用方法：`isPrideMonth`。这个方法也会检查系统属性`everyMonthIsPrideMonth`，如果它被设置为`true`，该方法将总是返回`true`。你可以通过在JVM参数中添加这个来实现。`-DeveryMonthIsPrideMonth=true`。

## 内置的旗帜形状
以下是FlagsLib内置的旗帜形状。任何mod都可以通过注册`FlagsLibFlagShapes`来贡献额外的形状。

## horizontal_stripes
一个由任意数量的同等大小的彩色条纹组成的基本旗帜。每种颜色都是一个条纹。第一种颜色是顶部的条纹，最后一种是底部的条纹。

你可以通过多次重复相同的颜色来完成非等量的条纹。

例子：彩虹旗、变性旗、pan旗、非二元旗，还有很多。

## vertical_stripes
一个由任意数量的同等大小的彩色条纹组成的基本旗帜。每种颜色都是一个条纹。第一种颜色是左边的条纹，最后一种是右边的条纹。

你可以通过多次重复相同的颜色来完成非等量的条纹。

例子：雌雄同体旗（非内置）。

##圆圈
一面有纯色背景的旗帜，前景是一个空心圆。第一种颜色是背景，第二种颜色是圆圈的颜色。额外的颜色会被忽略。

例子：双性人旗帜