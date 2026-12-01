lru
=========

A simple LRU cache implementation that also evicts elements when a specific size threshold is met. Used by [krakend-httpcache](https://github.com/krakend/krakend-httpcache).

[![Go Reference](https://pkg.go.dev/badge/github.com/krakend/lru.svg)](https://pkg.go.dev/github.com/krakend/lru)

### Usage

```
go get github.com/krakend/lru
```

```go
maxSize := (1024 * 1024 * 100) // 100 MB
maxItems := 100000

cache, err := lru.NewLruCache(maxSize, maxItems)

cache.Set("key1", "value")

value, exists := cache.Get("key1")

cache.Delete("key1")
```