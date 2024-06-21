# LostPapyrus Documentation

## Table of Contents
1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Getting Started](#getting-started)
4. [Routing](#routing)
    - [Basic Routing](#basic-routing)
    - [Route Parameters](#route-parameters)
    - [Handling JSON](#handling-json)
5. [Middlewares](#middlewares)
6. [Context](#context)
    - [Sending Responses](#sending-responses)
    - [Setting Status Codes](#setting-status-codes)
    - [Binding JSON](#binding-json)
7. [Contributing](#contributing)
8. [License](#license)

## Introduction

LostPapyrus is a minimalist and fast web framework for Go (Golang), inspired by Fiber. It aims to be easy to use, fast, and feature-rich, providing a broad range of functionalities for building web applications.

## Installation

To install LostPapyrus, use the following command:

```bash
go get -u github.com/simplyYan/LostPapyrus
```

## Getting Started

Here is a simple example to get you started with LostPapyrus:

```go
package main

import (
    "fmt"
    "github.com/simplyYan/LostPapyrus"
    "net/http"
)

func main() {
    app := lostpapyrus.New()

    app.Use(func(ctx *lostpapyrus.Context, next lostpapyrus.HandlerFunc) {
        fmt.Println("Middleware before")
        next(ctx, nil)
        fmt.Println("Middleware after")
    })

    app.Get("/", func(ctx *lostpapyrus.Context, _ lostpapyrus.HandlerFunc) {
        ctx.Send("Welcome to LostPapyrus!")
    })

    app.Get("/hello/:name", func(ctx *lostpapyrus.Context, _ lostpapyrus.HandlerFunc) {
        name := ctx.Params["name"]
        ctx.Send(fmt.Sprintf("Hello, %s!", name))
    })

    app.Post("/echo", func(ctx *lostpapyrus.Context, _ lostpapyrus.HandlerFunc) {
        var data map[string]interface{}
        if err := ctx.BindJSON(&data); err != nil {
            ctx.Status(http.StatusBadRequest).Send("Invalid JSON")
            return
        }
        ctx.JSON(data)
    })

    app.Listen(":3000")
}
```

## Routing

### Basic Routing

Define routes using the `Get` and `Post` methods.

```go
app.Get("/", func(ctx *lostpapyrus.Context, _ lostpapyrus.HandlerFunc) {
    ctx.Send("Welcome to LostPapyrus!")
})

app.Post("/submit", func(ctx *lostpapyrus.Context, _ lostpapyrus.HandlerFunc) {
    ctx.Send("Form submitted!")
})
```

### Route Parameters

Capture route parameters using the `:param` syntax.

```go
app.Get("/hello/:name", func(ctx *lostpapyrus.Context, _ lostpapyrus.HandlerFunc) {
    name := ctx.Params["name"]
    ctx.Send(fmt.Sprintf("Hello, %s!", name))
})
```

### Handling JSON

Handle JSON requests and responses easily.

```go
app.Post("/echo", func(ctx *lostpapyrus.Context, _ lostpapyrus.HandlerFunc) {
    var data map[string]interface{}
    if err := ctx.BindJSON(&data); err != nil {
        ctx.Status(http.StatusBadRequest).Send("Invalid JSON")
        return
    }
    ctx.JSON(data)
})
```

## Middlewares

Middlewares are functions that can intercept requests before they reach the final handler. You can use the `Use` method to define a middleware.

```go
app.Use(func(ctx *lostpapyrus.Context, next lostpapyrus.HandlerFunc) {
    fmt.Println("Middleware before")
    next(ctx, nil)
    fmt.Println("Middleware after")
})
```

## Context

The `Context` object provides methods and properties to handle requests and responses.

### Sending Responses

Use the `Send` method to send plain text responses.

```go
ctx.Send("Hello, World!")
```

### Setting Status Codes

Use the `Status` method to set HTTP status codes.

```go
ctx.Status(http.StatusBadRequest).Send("Bad Request")
```

### Binding JSON

Use the `BindJSON` method to parse JSON request bodies into Go structs.

```go
var data map[string]interface{}
if err := ctx.BindJSON(&data); err != nil {
    ctx.Status(http.StatusBadRequest).Send("Invalid JSON")
    return
}
```

## Contributing

We welcome contributions from the community. To contribute to LostPapyrus, you can:

1. **Open an Issue**: If you find a bug or have a feature request, please open an issue on the GitHub repository.

2. **Submit a Pull Request**: If you want to contribute code, fork the repository, make your changes, and submit a pull request. Please ensure your code follows the project's coding standards and includes appropriate tests.

---

Thank you for using LostPapyrus! If you have any questions or need further assistance, feel free to open an issue on the GitHub repository.