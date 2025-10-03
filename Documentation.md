<!DOCTYPE html>
<html>
<body>

<h1>ParamValidator</h1>

<p>A high-performance Go library for validating, filtering, and normalizing URL parameters with extensible plugin support.</p>

<h2>Features</h2>

<ul>
<li><strong>Parameter Validation</strong> - Validate URL parameters against predefined rules</li>
<li><strong>URL Filtering</strong> - Remove invalid parameters from URLs</li>
<li><strong>Plugin System</strong> - Extensible validation with built-in plugins</li>
<li><strong>Concurrent Safe</strong> - Thread-safe operations</li>
<li><strong>High Performance</strong> - Optimized for speed with minimal allocations</li>
<li><strong>Flexible Rules</strong> - Support for global and URL-specific rules</li>
<li><strong>Wildcard Support</strong> - Pattern matching for URLs and parameters</li>
<li><strong>Custom Callbacks</strong> - Dynamic validation with custom logic</li>
</ul>

<h2>Installation</h2>

<pre><code>go get github.com/smalloff/paramvalidator
</code></pre>

<h2>Quick Start</h2>

<h3>Basic Usage</h3>

<pre><code>package main

import (
    "fmt"
    "github.com/smalloff/paramvalidator"
)

func main() {
    // Create validator with rules
    pv, err := paramvalidator.NewParamValidator("/products?page=[5]&sort=[name,date]")
    if err != nil {
        panic(err)
    }

    // Validate URL
    isValid := pv.ValidateURL("/products?page=5&sort=name")
    fmt.Printf("URL valid: %t\n", isValid) // true

    // Filter URL - remove invalid parameters
    filtered := pv.FilterURL("/products?page=10&sort=name&invalid=value")
    fmt.Printf("Filtered URL: %s\n", filtered) // /products?sort=name
}
</code></pre>

<h2>Performance Benchmarks</h2>

<p>ParamValidator is optimized for high performance with minimal allocations:</p>

<table>
<tr><th>Operation</th><th>Iterations</th><th>Time/op</th><th>Allocations</th></tr>
<tr><td>ValidateURL</td><td>1,000,000</td><td>1072 ns/op</td><td>1 allocs/op</td></tr>
<tr><td>FilterURL</td><td>1,000,000</td><td>1054 ns/op</td><td>3 allocs/op</td></tr>
<tr><td>FilterQuery</td><td>1,630,462</td><td>658 ns/op</td><td>1 allocs/op</td></tr>
<tr><td>ValidateQuery</td><td>2,363,110</td><td>491 ns/op</td><td>0 allocs/op</td></tr>
<tr><td>Concurrent Validation</td><td>1,403,109</td><td>848 ns/op</td><td>3 allocs/op</td></tr>
<tr><td>Concurrent Normalization</td><td>3,611,492</td><td>320 ns/op</td><td>3 allocs/op</td></tr>
<tr><td>FilterQueryBytes (zero alloc)</td><td>2,234,452</td><td>553 ns/op</td><td>0 allocs/op</td></tr>
<tr><td>ValidateQueryBytes (zero alloc)</td><td>2,167,021</td><td>538 ns/op</td><td>0 allocs/op</td></tr>
</table>

<h3>Key Performance Features</h3>

<ul>
<li><strong>Zero-allocation paths</strong> for ValidateQuery and byte-based operations</li>
<li><strong>Efficient concurrent performance</strong> with minimal overhead</li>
<li><strong>Optimized string processing</strong> with reduced memory allocations</li>
<li><strong>Fast pattern matching</strong> for URL and parameter validation</li>
</ul>

<h2>Rule Syntax</h2>

<h3>Basic Rules</h3>

<pre><code>// Single value
"page=[5]"

// Enum values  
"sort=[name,date,price]"

// Key-only parameter (no value expected)
"active=[]"

// Callback parameter (custom validation)
"token=[?]"

// Allow any value
"param=[*]"

// Inversion of the rule
"param=![]" // Forbid parameters without a value
"param=![*]" // Keys only
"param=![5]" // Everything except 5

Support ##comments and line breaks

</code></pre>

<h3>URL-Specific Rules</h3>

<pre><code>// Different rules for different URLs
"/products?page=[5]&category=[electronics,books];/users?role=[admin,user]"
</code></pre>

<h2>Plugins</h2>

<p>ParamValidator includes several built-in plugins for advanced validation:</p>

<h3>Comparison Plugin (>=, <=, >, <)</h3>

<pre><code>pv, err := paramvalidator.NewParamValidator(
    "age=[cmp:>18]&score=[cmp:>=50]&price=[cmp:<1000]",
    paramvalidator.WithPlugins(plugins.NewComparisonPlugin()),
)
</code></pre>

<h3>Length Plugin (>=, <=, !=, >, <, =)</h3>

<pre><code>pv, err := paramvalidator.NewParamValidator(
    "username=[len:>5]&password=[len:8..20]&token=[len:32]",
    paramvalidator.WithPlugins(plugins.NewLengthPlugin()),
)
</code></pre>

<h3>Range Plugin (min-max, min..max, -min..-max)</h3>

<pre><code>pv, err := paramvalidator.NewParamValidator(
    "level=[range:1-10]&percentage=[range:0-100]&temp=[range:-20..40]",
    paramvalidator.WithPlugins(plugins.NewRangePlugin()),
)
</code></pre>

<h3>Pattern Plugin (start*, *containts* ,*end)</h3>

<pre><code>pv, err := paramvalidator.NewParamValidator(
    "file=[in:*test*]&email=[in:*@*]&id=[in:*user*]",
    paramvalidator.WithPlugins(plugins.NewPatternPlugin()),
)
</code></pre>

<h2>API Reference</h2>

<h3>Core Methods</h3>

<pre><code>// ValidateURL validates entire URL (1072 ns/op, 1 alloc)
func (pv *ParamValidator) ValidateURL(url string) bool

// FilterURL removes invalid parameters from URL (1054 ns/op, 3 allocs)
func (pv *ParamValidator) FilterURL(url string) string

// ValidateQuery validates query string (491 ns/op, 0 allocs)
func (pv *ParamValidator) ValidateQuery(urlPath, query string) bool

// FilterQuery filters query string (658 ns/op, 1 alloc)
func (pv *ParamValidator) FilterQuery(urlPath, query string) string

// Zero-allocation byte-based methods
func (pv *ParamValidator) FilterQueryBytes(urlPath, query, resultBuf []byte) []byte

func (pv *ParamValidator) ValidateQueryBytes(urlPath, query []byte) bool

</code></pre>

<h3>Other methods</h3>
<pre><code>

// Rule syntax check
func (pv *paramvalidator.ParamValidator) CheckRules(rulesStr string) error

// Forceful resource cleanup
func (pv *paramvalidator.ParamValidator) ClearRules()

// Rules parsing
func (pv *paramvalidator.ParamValidator) ParseRules(rulesStr string) error

// Setting user-defined callback function to handle the key=[?] rule
func (pv *paramvalidator.ParamValidator) SetCallback(callback paramvalidator.CallbackFunc)

</code></pre>


<h2>Advanced Usage</h2>

<h3>High-Performance Byte Operations</h3>

<pre><code>// Zero-allocation filtering for maximum performance
urlPath := []byte("/api/data")
query := []byte("page=5&limit=10&invalid=value")
resultBuf := make([]byte, 0, 256)

filtered := pv.FilterQueryBytes(urlPath, query, resultBuf)
// filtered contains only valid parameters, zero allocations
</code></pre>

<h3>Concurrent Usage</h3>

<pre><code>// Validator is completely thread-safe
var wg sync.WaitGroup
for i := 0; i < 1000; i++ {
    wg.Add(1)
    go func(i int) {
        defer wg.Done()
        // Safe concurrent access with minimal performance impact
        isValid := pv.ValidateURL(fmt.Sprintf("/api?page=%d", i%10))
        _ = isValid
    }(i)
}
wg.Wait()
</code></pre>

<h2>Use Cases</h2>

<h3>Web Application Security</h3>

<pre><code>func APIHandler(w http.ResponseWriter, r *http.Request) {
    pv, _ := paramvalidator.NewParamValidator(`
        /api/users?page=[1,5,10]&limit=[10,20,50]&role=[admin,user];
        /api/products?category=[electronics,books]&sort=[name,price]
    `)

    if !pv.ValidateURL(r.URL.String()) {
        http.Error(w, "Invalid parameters", http.StatusBadRequest)
        return
    }
    
    // Process validated request
}
</code></pre>

<h3>URL Normalization Service</h3>

<pre><code>func NormalizeURLs(urls []string) []string {
    pv, _ := paramvalidator.NewParamValidator(`
        page=[1,5,10]&limit=[10,20,50]&sort=[name,date]
    `)
    
    normalized := make([]string, len(urls))
    for i, url := range urls {
        normalized[i] = pv.FilterURL(url) // Fast filtering
    }
    return normalized
}
</code></pre>

<h2>Best Practices</h2>

<ul>
<li><strong>Use ValidateQuery/FilterQuery</strong> when you already have separated URL path and query for better performance</li>
<li><strong>Use byte-based methods</strong> in performance-critical paths to eliminate allocations</li>
<li><strong>Reuse validator instances</strong> - they are thread-safe and parsing rules is expensive</li>
<li><strong>Combine multiple rules</strong> in single validator rather than creating multiple validators</li>
<li><strong>Use plugins sparingly</strong> - they add overhead but provide powerful validation capabilities</li>
</ul>

<h2>License</h2>

<p>MIT License</p>

</body>
</html>