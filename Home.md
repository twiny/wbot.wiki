## WBot - a web crawler

A configurable, thread-safe web crawler, provides a minimal interface for crawling and downloading web pages.

- API
  - [Interfaces](#Interfaces)
  - [Functions](#Functions)

- Example
  - [Install](#Install)
  - example: [default options](#Example1)
  - example: [bbolt store & queue](#Example2)

### API

#### Interfaces
```go
// Fetcher
type Fetcher interface {
	Fetch(req Request) (Response, error)
	Close() error
}
```
```go
// Store
type Store interface {
	Visited(link string) bool
	Close() error
}
```
```go
// Queue
type Queue interface {
	Enqueue(req Request) error
	Dequeue() (Request, error)
	Next() bool
	Close() error
}
```
```go
// Logger
type Logger interface {
	Send(rep Report)
	Close() error
}
```

#### Functions
```go
// NewWBot
func NewWBot(opts ...Option) *WBot
```
```go
// Crawl
func (wb *WBot) Crawl(link string) error
```
```go
// SetOptions
func (wb *WBot) SetOptions(opts ...Option)
```
```go
// Stream
func (wb *WBot) Stream() <-chan Response
```
```go
// Close
func (wb *WBot) Close()
```

### Example

#### Install
requires Go1.18

`go get github.com/twiny/wbot`

#### Example1:
```go
package main

import (
	"fmt"
	"time"

	"github.com/twiny/wbot"
)

//
func main() {
	// options
	opts := []wbot.Option{
		wbot.SetMaxDepth(5),
		wbot.SetParallel(10),
		wbot.SetRateLimit(1, 1*time.Second),
		wbot.SetMaxBodySize(1024 * 1024),
		wbot.SetUserAgents([]string{"Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"}),
	}

	// wbot
	bot := wbot.NewWBot(opts...)
	defer bot.Close()

	// crawl
	site := `https://crawler-test.com/`

	// stream
	go func() {
		count := 0
		for resp := range bot.Stream() {
			count++
			fmt.Printf("num: %d - depth: %d - visited url:%s - status:%d - body len: %d\n", count, resp.Depth, resp.URL.String(), resp.Status, len(resp.Body))
		}
	}()

	if err := bot.Crawl(site); err != nil {
		panic(err)
	}

	fmt.Println("done")
}
```

#### Example2:

```go
package main

import (
	"fmt"
	"log"
	"time"

	"github.com/twiny/wbot"
	"github.com/twiny/wbot/plugin/queue"
	"github.com/twiny/wbot/plugin/store"
	"go.etcd.io/bbolt"
)

//
func main() {
	// bbolt
	db, err := bbolt.Open("./tmp/my.db", 0666, nil)
	if err != nil {
		log.Println(err)
		return
	}

	store, err := store.NewBStore(db)
	if err != nil {
		log.Println(err)
		return
	}

	queue, err := queue.NewBQueue(db)
	if err != nil {
		log.Println(err)
		return
	}

	// options
	opts := []wbot.Option{
		wbot.SetMaxDepth(3),
		wbot.SetParallel(10),
		wbot.SetRateLimit(10, 1*time.Second),
		wbot.SetMaxBodySize(1024 * 1024),
		wbot.SetUserAgents([]string{"Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"}),
		//
		wbot.SetQueue(queue),
		wbot.SetStore(store),
	}

	// wbot
	bot := wbot.NewWBot(opts...)
	defer bot.Close()

	// crawl
	site := `https://crawler-test.com/`

	// stream
	count := 0
	go func() {
		for resp := range bot.Stream() {
			count++
			fmt.Printf("num: %d - depth: %d - visited url: %s - status: %d - body len: %d\n", count, resp.Depth, resp.URL.String(), resp.Status, len(resp.Body))
		}
	}()

	if err := bot.Crawl(site); err != nil {
		panic(err)
	}

	fmt.Println("done")
}
```