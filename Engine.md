## Description

This is the main engine it self, it is implemented in `github.com/shoriwe/static/pkg/engine`, it handles all the project configuration, file manipulation, **Go to JavaScript/WASM** compilation

## Usage

### Templates, Scripts and assets search

#### Templates

The engine will need to know where to find all the templates file you prepared. For that you can approach the function **`LoadTemplates`** and pass to it the location of the directory that contains them.

```go
func LoadTemplates(location string) (Templates, error)
```

##### Usage example

```go
templates, loadError = engine.LoadTemplates("/path/to/my-project/templates")
if loadError != nil {
	t.Fatal(loadError)
}
```

#### Scripts

The engine auto compiles all the requested **Go** packages into **JavaScript**. To let the engine know where to find those packages approach the function **`LoadScripts`** and pass to it the location of the folder where they are and the output directory.

```go
func LoadScripts(location, output string) (Scripts, error)
```

**IMPORTANT**: In **`location`** you should only put directories containing a valid Go main package. For example:

```plaintext
scripts/
└── hello-world
    └── main.go
```

##### What is the `output` directory

When you call `Generate` with a valid directory path, in the sense of **Scripts** all the compiled JavaScript code will be written to `/path/passed/to/generate/output`.

##### Usage example

```go
scripts, loadError = engine.LoadScripts(
	"/path/to/my-project/scripts", // This is the folder to search for the packages
	"js",                          // When you call generate the compiled scripts will be stored in `/path/passed/to/generate/js`
)
if loadError != nil {
	t.Fatal(loadError)
}
```

#### Assets

The engine auto compiles all the requested **Go** packages into **JavaScript**. To let the engine know where to find those packages approach the function **`LoadScripts`** and pass to it the location of the folder where they are and the output directory.

```go
func LoadAssets(location, outputFolder string) (Assets, error)
```

##### What is the `output` directory

When you call `Generate` with a valid directory path, in the sense of **Assets** all the assets will be written to `/path/passed/to/generate/output`.

##### Usage example

```go
assets, loadError = engine.LoadAssets(
	"/path/to/my-project/scripts",  // This is the path to start looking for assets
	"static"                        // When you call generate the assets will be stored in `/path/passed/to/generate/static`
)
if loadError != nil {
	t.Fatal(loadError)
}
```

### Engine creation

To create a new engine you can approach the function **`NewEngine`** and pass to it the created templates, scripts and assets references.

```go
func NewEngine(templates Templates, scripts Scripts, assets Assets) *Engine
```

#### Example

```go
myEngine := engine.NewEngine(
	templates,
	scripts,
	assets,
)
```

### Template search and rendering

To idiomatically load and render the templates you specific with **`LoadTemplates`**, you can approach the **`RenderTemplate`** function and pass to it the relative path from the specified folder.

```go
func (engine *Engine) RenderTemplate(template_ string, symbolMap map[string]string) ([]byte, error)
```

#### Example

Having a template `templates/index-template.html`. You can call load and render it automatically with:

```go
renderedTemplate, renderError := e.RenderTemplate(
	"index-template.html",     // Relative path from `templates`
	map[string]string{
		"url": scriptUrl,  // Passing a symbol to the template
	},
)
if renderError != nil {
	return nil, renderError
}
```

### Getting Web pass of preloaded assets and scripts

To easy manage web access to that resources, you can provide the relative path to each one with.

For assets:

```go
func (engine *Engine) AssetURL(asset string) (string, error)
```

For scripts:

```go
func (engine *Engine) ScriptURL(script string) (string, error)
```

#### Example

```go
webPath, foundError := myEngine.AssetURL("images/gopher.png") // Web path for the file in `assets/images/gopher.png`
if foundError != nil { // If there is no file with that relative path
	panic(foundError
}
```

### Minify your resulting JavaScript, HTML and JSON files

- html

```go
func (engine *Engine) MinifyHTML(content []byte) ([]byte, error)
```

- javascript

```go
func (engine *Engine) MinifyJS(content []byte) ([]byte, error)
```

- json

```go
func (engine *Engine) MinifyJson(content []byte) ([]byte, error)
```

### Handle a new web path

To handle custom paths in your page, you can specify them with **`HandlePath`**, and pass to it the path you want to support and the function that will generate the content of it.

```go
func (engine *Engine) HandlePath(newPath string, loader ContentGenerator) error
```

#### Example

```go
handlingError := myEngine.HandlePath("/index.html",
	func(e *engine.Engine) ([]byte, error) {
		scriptUrl, getError := e.ScriptURL("hello-world")
		if getError != nil {
			return nil, getError
		}
		renderedTemplate, renderError := e.RenderTemplate("index.html",
			map[string]string{
				"url": scriptUrl,
			},
		)
		if renderError != nil {
			return nil, renderError
		}
		return e.MinifyHTML(renderedTemplate)
	},
)
if handlingError != nil {
	panic(handlingError)
}
```

### Generate the page

Finally when you are ready to export all your project call the **`Generate`** and a pass to it the path where you will want to write everything.

```go
func (engine *Engine) Generate(output string) error
```

#### Example

```go
generationError := myEngine.Generate("www/") // Output everything to the `www` folder
if generationError != nil {
	t.Fatal(generationError)
}
```