# Form Field Extractor Wiki

Welcome to the Form Field Extractor wiki! This wiki provides comprehensive documentation for using and contributing to the Form Field Extractor library.

## Quick Navigation

- [Installation Guide](Installation-Guide)
- [Usage Guide](Usage-Guide)
- [API Reference](API-Reference)
- [Examples](Examples)
- [Contributing Guide](Contributing-Guide)
- [Troubleshooting](Troubleshooting)

## Overview

Form Field Extractor is a powerful Go library that extracts form fields from both PDF files and HTML web forms. It provides:

- Unified interface for both PDF and HTML forms
- Clean, idiomatic Go API
- CLI tool for quick testing
- Comprehensive configuration options
- Production-ready error handling

## Quick Start

### Library Usage

```go
package main

import (
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func main() {
    s := scrapper.New()
    fields, err := s.ExtractFields("https://example.com/form.pdf")
    // Handle fields...
}
```

### CLI Usage

```bash
scrapper -url https://example.com/form.pdf
```

## Getting Help

- Check the [Troubleshooting](Troubleshooting) guide for common issues
- Open an [issue](https://github.com/josephmowjew/form-field-extractor/issues) for bugs
- Submit a [pull request](https://github.com/josephmowjew/form-field-extractor/pulls) for improvements 