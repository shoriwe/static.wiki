## Description

The templating tool is implemented in `github.com/shoriwe/static/pkg/template` and is a simple find and replace templating system.

## Formats

The templating system handles three main types of holders.

### Find and replace

This is handle with `(( NAME ))` where the **`NAME`** specified is replaced with the value of a map.

#### Example

```go
package main

import (
	"strings"
	"github.com/shoriwe/static/pkg/template"
)

const sampleTemplate = "Hello (( person_name ))!"

func main(){
	findAndReplace := map[string]string{
		"person_name": "John",
	}
	myTemplate := template.NewTemplate(strings.NewReader(sampleTemplate), findAndReplace)
	result, compileError := myTemplate.Compile()
	if compileError != nil {
		panic(compileError)
	}
	println(string(result))
```


### Execute `gplasma` code

This is handle with `[[ CODE ]]` where the **`CODE`** will be executed as a **gplasma** script.

#### Example

```go
package main

import (
	"strings"
	"github.com/shoriwe/static/pkg/template"
)

const sampleTemplate = `Hello [[
	whoami = "John"
	println(whoami)
]]!`

func main(){
	myTemplate := template.NewTemplate(strings.NewReader(sampleTemplate), nil)
	result, compileError := myTemplate.Compile()
	if compileError != nil {
		panic(compileError)
	}
	println(string(result))
```

### Auto compile `Go` to `JavaScript`

This is handle with `{{ CODE }}` where the **`CODE`** will be the **Go** code that will be compiled to JavaScript.

#### Example

```go
package main

import (
	"strings"
	"github.com/shoriwe/static/pkg/template"
)

const sampleTemplate = `<script>
{{
	package main

	func main(){
		println("Hello front browser debug console!")
	}
}}
</script>`

func main(){
	myTemplate := template.NewTemplate(strings.NewReader(sampleTemplate), nil)
	result, compileError := myTemplate.Compile()
	if compileError != nil {
		panic(compileError)
	}
	println(string(result))
```