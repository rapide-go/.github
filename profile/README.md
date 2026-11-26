# Rapide

### Expressive DX. Go 1.27 Generics. Single Binary.

**Rapide** is a full-stack, zero-dependency Go 1.27 web framework inspired by **Laravel** — built on Go 1.27 and the Go standard library.

Deploy an entire modern web application — HTTP server, generic ORM, SQL-backed queues & chains/batches, task scheduler, persistent sessions, cache, Sanctum API tokens, Socialite OAuth2, real-time Live Inertia props, auto-generated TypeScript routes & types, OpenAPI 3.1 docs, and observability — as **one compiled binary** with zero external infrastructure required to start.

---

## Repositories

| Repository | Description | Install |
| :--- | :--- | :--- |
| **[rapide-go/rapide](https://github.com/rapide-go/rapide)** | Core zero-dependency Go 1.27 full-stack web framework & CLI | `go get github.com/rapide-go/rapide@v0.1.1` |
| **[rapide-go/inertia-go](https://github.com/rapide-go/inertia-go)** | Standalone, framework-agnostic Inertia.js v3 adapter for Go | `go get github.com/rapide-go/inertia-go@v0.1.2` |
| **[rapide-go/watch](https://github.com/rapide-go/watch)** | Real-time observability dashboard (`/_watch`) for Rapide apps | `go get github.com/rapide-go/watch@v0.1.1` |
| **[rapide-go/starter](https://github.com/rapide-go/starter)** | Full-stack Inertia.js v3 + Svelte 5 + SQLite reference starter app | `git clone https://github.com/rapide-go/starter` |
| **[rapide-go/docs](https://github.com/rapide-go/docs)** | Complete 39-page feature-by-feature documentation manual | [Browse Docs](https://github.com/rapide-go/docs/blob/main/index.md) |

---

## Quick Taste

```go
// app/http/requests/post_request.go
type CreatePostRequest struct {
    Title string `json:"title" validate:"required,min=3,max=140"`
    Body  string `json:"body" validate:"required,min=10"`
}

func (r *CreatePostRequest) PrepareForValidation() {
    r.Title = strings.TrimSpace(r.Title)
}

// app/http/controllers/post_controller.go
var Posts = &PostController{}

type PostController struct{}

func (ctrl *PostController) Store(c *ctx.Ctx, in requests.CreatePostRequest) (models.Post, error) {
    post, err := query.Query[models.Post]().Create(models.Post{
        Title: in.Title,
        Slug:  str.Slug(in.Title),
        Body:  in.Body,
    })
    if err != nil {
        return models.Post{}, err
    }

    cache.Forget("posts:all")
    events.Dispatch(events.PostPublished{Post: post})
    return post, nil
}

// routes/api.go
func RegisterAPI(r *router.Router) {
    r.Group("/api", func(api *router.Router) {
        api.Use(middleware.Throttle(60, time.Minute))
        api.GetTyped("/posts", controllers.Posts.Index).SetName("posts.index")
        api.PostTyped("/posts", controllers.Posts.Store).SetName("posts.store")
    })
}
```

---

## Why Rapide?

- **Zero external dependencies in core** — pure Go 1.27 standard library (`CGO_ENABLED=0` single-binary builds).
- **End-to-end TypeScript codegen (`go run . gen:ts`)** — generates `types.ts`, typed `routes.ts`, and `live.ts` directly from Go routes & structs.
- **Real-time Live Inertia Props (`/_inertia/live`)** — `events.Dispatch(...)` automatically triggers targeted browser partial reloads over native SSE (no WebSockets, no Redis).
- **Hardened by default** — CSRF protection, session-fixation regeneration, open-redirect guards, bounded request/upload decoding, `os.OpenRoot` storage confinement, and security headers out of the box.
