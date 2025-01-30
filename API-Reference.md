# API Reference

This page documents the complete API reference for the Form Field Extractor library.

## Core Types

### Scrapper

The main interface for extracting form fields:

```go
type Scrapper struct {
    // Contains configuration and internal state
}

// Create a new scrapper instance
func New(options ...Option) *Scrapper

// Extract fields from a URL
func (s *Scrapper) ExtractFields(url string) ([]FormField, error)
```

### FormField

Represents a single form field:

```go
type FormField struct {
    Name     string `json:"name"`     // Field name/identifier
    Type     string `json:"type"`     // Field type (text, select, etc.)
    Label    string `json:"label"`    // Human-readable label
    Required bool   `json:"required"` // Whether the field is required
    Value    string `json:"value"`    // Default/current value
}
```

### Configuration

Configuration options and their defaults:

```go
// Option function type for configuration
type Option func(*Config)

// Available options
func WithTimeout(timeout time.Duration) Option
func WithMaxAttempts(attempts int) Option

// Default values
const (
    DefaultTimeout     = 30 * time.Second
    DefaultMaxAttempts = 3
)
```

## Field Types

The library supports the following field types:

- `text` - Text input fields
- `select` - Dropdown/select fields
- `textarea` - Multiline text fields
- `checkbox` - Checkbox fields
- `radio` - Radio button fields
- `file` - File upload fields
- `hidden` - Hidden fields
- `submit` - Submit buttons
- `button` - Regular buttons
- `email` - Email input fields
- `password` - Password input fields
- `number` - Numeric input fields
- `tel` - Telephone number fields
- `url` - URL input fields
- `date` - Date input fields
- `time` - Time input fields
- `datetime-local` - Date and time fields

## Error Handling

The library returns detailed errors that implement the standard `error` interface:

```go
// Common error types
var (
    ErrInvalidURL        = errors.New("invalid URL")
    ErrUnsupportedFormat = errors.New("unsupported format")
    ErrTimeout          = errors.New("operation timed out")
    ErrExtraction       = errors.New("extraction failed")
)
```

## Examples

### Basic Usage

```go
package main

import (
    "encoding/json"
    "fmt"
    "log"
    
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func main() {
    // Create scrapper with default options
    s := scrapper.New()
    
    // Extract fields
    fields, err := s.ExtractFields("https://example.com/form.pdf")
    if err != nil {
        log.Fatal(err)
    }
    
    // Print as JSON
    json.NewEncoder(os.Stdout).Encode(fields)
}
```

### With Custom Options

```go
package main

import (
    "time"
    "github.com/josephmowjew/form-field-extractor/pkg/scrapper"
)

func main() {
    // Create scrapper with custom options
    s := scrapper.New(
        scrapper.WithTimeout(45 * time.Second),
        scrapper.WithMaxAttempts(5),
    )
    
    // Use as normal...
}
```

## Best Practices

1. **Error Handling**
   - Always check returned errors
   - Use appropriate error types for different scenarios
   - Implement retry logic for transient failures

2. **Resource Management**
   - Close resources when done
   - Use appropriate timeouts
   - Handle context cancellation

3. **Configuration**
   - Use reasonable timeout values
   - Adjust max attempts based on reliability needs
   - Consider environment constraints

4. **Performance**
   - Reuse scrapper instances when possible
   - Process forms concurrently when appropriate
   - Monitor memory usage with large forms

For more examples and use cases, see the [Examples](Examples) page. 