# Installation Guide

This guide covers different ways to install and set up the Form Field Extractor.

## Prerequisites

- Go 1.22 or newer
- Chrome/Chromium (for HTML form extraction)
- Git (optional, for development)

## Installing as a Library

### Using go get

```bash
# Latest version
go get github.com/josephmowjew/form-field-extractor

# Specific version
go get github.com/josephmowjew/form-field-extractor@v0.1.1
```

### Using go.mod

Add to your `go.mod`:

```go
require github.com/josephmowjew/form-field-extractor v0.1.1
```

Then run:

```bash
go mod download
```

## Installing the CLI Tool

### From Source

```bash
# Clone the repository
git clone https://github.com/josephmowjew/form-field-extractor.git
cd form-field-extractor

# Install dependencies
go mod download

# Build the CLI tool
go build -o scrapper ./cmd/scrapper

# Optional: Move to your PATH
sudo mv scrapper /usr/local/bin/
```

## Verifying Installation

### Library Installation

Create a test file `test.go`:

```go
package main

import (
    "fmt"
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func main() {
    s := scrapper.New()
    fmt.Println("Form Field Extractor initialized successfully!")
}
```

Run it:

```bash
go run test.go
```

### CLI Installation

```bash
scrapper -help
```

## Troubleshooting

### Common Issues

1. **Chrome/Chromium not found**
   - Ensure Chrome/Chromium is installed
   - Set CHROME_PATH environment variable if needed

2. **Go version mismatch**
   - Update Go to version 1.22 or newer
   - Check with `go version`

3. **Dependencies issues**
   - Clear module cache: `go clean -modcache`
   - Update dependencies: `go get -u all`

For more issues, see the [Troubleshooting](Troubleshooting) guide. 