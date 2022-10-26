# Library

**We recommend that you use existing libraries for direct use or secondary authoring**

At [HelperLib](https://github.com/LiteLScript-Dev/HelperLib)

# Built source

1. Create a new online repository

2. Add the following to `manifest_real.json` **or clone [HelperLib](https://github.com/LiteLScript-Dev/HelperLib)**

```json
{
	"name": "Github上的官方补全库",
	"source": "https://github.com/LiteLScript-Dev/HelperLib",
	"library": [
		{
			"type": "dts",
			"name": "JS/TS补全库",
			"version": "1.0.2",
			"index": ".*/src/index.d.ts",
			"language": "zh-hant",
			"download_url": "https://github.com/LiteLScript-Dev/HelperLib/archive/refs/heads/master.zip"
		}
	]
}
```
if you want to add a language support, you can add an element to'library'

### `type`

* **dts** TypeScriptDTS
* **sumneko.lua** [sumneko.lua](https://github.com/sumneko/lua-language-server) (Not supported yet)

3. Make sure that `http(s)://yourrepo/manifest_real.json` can be accessed properly

4. fill in aids's `ConfigPlane`