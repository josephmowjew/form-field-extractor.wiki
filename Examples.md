# Examples

This page provides various examples of using the Form Field Extractor library.

## PDF Form Examples

### Basic PDF Form Extraction

```go
package main

import (
    "encoding/json"
    "fmt"
    "log"
    
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func main() {
    s := scrapper.New()
    
    // Extract from a PDF form
    fields, err := s.ExtractFields("https://example.com/form.pdf")
    if err != nil {
        log.Fatal(err)
    }
    
    // Pretty print the results
    json, _ := json.MarshalIndent(fields, "", "  ")
    fmt.Println(string(json))
}
```

### PDF Form with Custom Timeout

```go
package main

import (
    "time"
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func main() {
    s := scrapper.New(
        scrapper.WithTimeout(45 * time.Second),
    )
    
    fields, err := s.ExtractFields("https://example.com/large-form.pdf")
    // Handle results...
}
```

## HTML Form Examples

### Basic HTML Form Extraction

```go
package main

import (
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func main() {
    s := scrapper.New()
    
    // Extract from an HTML form
    fields, err := s.ExtractFields("https://example.com/contact.html")
    // Handle results...
}
```

### HTML Form with Retries

```go
package main

import (
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func main() {
    s := scrapper.New(
        scrapper.WithMaxAttempts(5),
    )
    
    fields, err := s.ExtractFields("https://example.com/dynamic-form.html")
    // Handle results...
}
```

## Advanced Examples

### Concurrent Form Processing

```go
package main

import (
    "sync"
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func main() {
    urls := []string{
        "https://example.com/form1.pdf",
        "https://example.com/form2.pdf",
        "https://example.com/form3.html",
    }
    
    var wg sync.WaitGroup
    s := scrapper.New()
    
    for _, url := range urls {
        wg.Add(1)
        go func(url string) {
            defer wg.Done()
            fields, err := s.ExtractFields(url)
            if err != nil {
                log.Printf("Error processing %s: %v", url, err)
                return
            }
            // Handle fields...
        }(url)
    }
    
    wg.Wait()
}
```

### Custom Error Handling

```go
package main

import (
    "time"
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func processForm(url string) error {
    s := scrapper.New(
        scrapper.WithTimeout(30 * time.Second),
        scrapper.WithMaxAttempts(3),
    )
    
    fields, err := s.ExtractFields(url)
    if err != nil {
        switch err {
        case scrapper.ErrInvalidURL:
            return fmt.Errorf("invalid URL %s: %w", url, err)
        case scrapper.ErrTimeout:
            return fmt.Errorf("timeout processing %s: %w", url, err)
        case scrapper.ErrUnsupportedFormat:
            return fmt.Errorf("unsupported format for %s: %w", url, err)
        default:
            return fmt.Errorf("unknown error processing %s: %w", url, err)
        }
    }
    
    // Process fields...
    return nil
}
```

## CLI Examples

### Basic Usage

```bash
# Extract from PDF
scrapper -url https://example.com/form.pdf

# Extract from HTML
scrapper -url https://example.com/form.html
```

### With Options

```bash
# Custom timeout
scrapper -url https://example.com/form.pdf -timeout 45s

# Custom retry attempts
scrapper -url https://example.com/form.html -max-attempts 5
```

For more detailed API documentation, see the [API Reference](API-Reference) page. 