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
Sometimes you don't actually want all of the available flags to be used in game. In this scenario, you'd use a flag configuration file. These are located in 2 different places, either `assets/pride/flags.json` for resource packs, or `config/pride.json` for a config file. Config files have a higher priority than resource pack ones. They use the same format, but the scenario where you might use one over the other may vary. Here is an example limiting available flags to only the trans flag, even if other flags are registered.
```json
{
	"flags": [
		"transgender"
	]
}
```

***

## 简体中文 (Simplified Chinese):

### 添加旗帜
旗帜是json文件，位于`assets/[命名空间]/flags/[名称].json`。命名空间并不重要，文件的名字是它的ID，每个ID只有一个会被加载。标志有一个形状（如果省略将默认为`pride:horizontal_stripes`）和一组颜色。下面的例子是trans旗帜。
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
有时你实际上并不希望在游戏中使用所有可用的旗帜。在这种情况下，你会使用一个旗帜配置文件。这些文件位于两个不同的地方，要么是`assets/pride/flags.json`用于资源包，要么是`config/pride.json`用于配置文件。配置文件比资源包文件有更高的优先权。它们使用相同的格式，但你可能使用一个而不是另一个的情况可能有所不同。下面是一个限制可用旗帜的例子，只有trans旗帜，即使其他旗帜已经注册。
```json
{
	"flags": [
		"transgender"
	]
}
```