# Rapide

### Idiomatic Go 1.27. Batteries Included. Single Binary.

**Rapide** is a cohesive, zero-dependency Go 1.27 web framework built directly on `net/http`, `context.Context`, explicit dependency injection, and Go 1.27 generic receiver methods.

Ship an entire modern web application — `ServeMux` routing, graceful server lifecycle, `database.DB` generics (with optional `sqlc` support), SQL-backed queues, task scheduler, sessions, Sanctum API tokens, Socialite OAuth2, real-time Live Inertia props, TypeScript route/type codegen, OpenAPI 3.1 docs, and `/_watch` observability — as **one compiled binary** with zero external infrastructure required.

---

## Repositories

| Repository | Description | Install |
| :--- | :--- | :--- |
| **[rapide-go/rapide](https://github.com/rapide-go/rapide)** | Core zero-dependency Go 1.27 web framework & CLI | `go get github.com/rapide-go/rapide@latest` |
| **[rapide-go/inertia-go](https://github.com/rapide-go/inertia-go)** | Standalone, framework-agnostic Inertia.js v3 adapter for Go | `go get github.com/rapide-go/inertia-go@latest` |
| **[rapide-go/watch](https://github.com/rapide-go/watch)** | Real-time observability dashboard (`/_watch`) for Rapide apps | `go get github.com/rapide-go/watch@latest` |
| **[rapide-go/starter](https://github.com/rapide-go/starter)** | Full-stack Inertia.js v3 + Svelte 5 + SQLite + sqlc starter app | `git clone https://github.com/rapide-go/starter` |
| **[rapide-go/docs](https://github.com/rapide-go/docs)** | Complete documentation manual | [Browse Docs](https://github.com/rapide-go/docs/blob/main/index.md) |

---

## Quick Taste

```go
// app/http/handlers/posts.go
type Posts struct {
	DB    *database.DB
	Cache *cache.Cache
}

type CreatePostRequest struct {
	Title string `json:"title" validate:"required,min=3,max=140"`
	Body  string `json:"body" validate:"required,min=10"`
}

func (h *Posts) Store(ctx context.Context, in CreatePostRequest) (models.Post, error) {
	if err := validation.Validate(&in); err != nil {
		return models.Post{}, err
	}

	post, err := h.DB.One[models.Post](ctx,
		`INSERT INTO posts (title, slug, body) VALUES (?, ?, ?) RETURNING *`,
		in.Title, str.Slug(in.Title), in.Body,
	)
	if err != nil {
		return models.Post{}, err
	}

	_ = h.Cache.Delete(ctx, "posts:all")
	return post, nil
}

// routes/routes.go
func Register(r *rapide.Router, d Deps) {
	posts := &handlers.Posts{DB: d.DB, Cache: d.Cache}

	r.Group("/api", func(api *rapide.Router) {
		api.Use(middleware.Throttle(60, time.Minute))
		rapide.RegisterJSON(api, http.MethodPost, "/posts", posts.Store).Name("posts.store")
	})
}
```

---

## Why Rapide?

- **Idiomatic Go, zero magic** — no runtime IoC container, no global facades, and no `init()` side effects. Every dependency is wired explicitly and checked by the compiler.
- **Built on modern Go 1.27 stdlib** — `net/http.ServeMux` routing, standard `func(http.Handler) http.Handler` middleware, `encoding/json/v2`, `uuid.NewV7()`, `slog.NewMultiHandler`, `http.NewCrossOriginProtection()` CSRF, `os.Root` confined storage, and `iter.Seq2` streaming.
- **Optional `sqlc` support** — `*database.DB` and `*database.Tx` implement `sqlc`'s `DBTX` interface directly, so `sqlc` queries reuse your pool and trigger `/_watch` query hooks automatically.
- **End-to-end TypeScript codegen (`go run . typegen`)** — emits `types.ts`, typed `routes.ts`, and `live.ts` directly from Go routes & structs.
- **Real-time Live Inertia Props (`/_inertia/live`)** — `inertia.NotifyLive` triggers targeted browser partial reloads over native SSE (no WebSockets, no Redis).