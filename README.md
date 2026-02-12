# 🚀 lsgo (pronounced "lets go")

> *"Simplicity is the ultimate sophistication."* — Leonardo da Vinci  
> *"But sophistication without performance is just complexity."* — Me, probably, while building this

## 📋 The Brief

**lsgo** (say it with me: *lets-go* 🎤) is a Language Server Protocol (LSP) implementation for Go that's **simple in spirit but ambitious in scope**. 

Simple because it's written in pure Go with minimal dependencies.  
Ambitious because it aims to be **blazing fast**, **easy to extend**, and **compatible with every editor that speaks LSP** — Neovim, Zed, VS Code, you name it.

We're not here to replace `gopls`.  
We're here to **learn**, **experiment**, and maybe build something that sparks joy. ✨

```go
// This is lsgo in one line:
fmt.Println("Hello from the other side of the editor")
```

---

## 🧠 Why lsgo?

Because sometimes you don't need a battleship when a speedboat will do.  
Because writing tooling in Go is fun.  
Because understanding LSP by building it is the best way to master it.

Also, `lsgo` sounds cool when you say it fast. Try it: *lets-go, lets-go, lets-go* — feels like a chant. 🏆

---

## 🧰 Features (planned & growing)

- [x] Initialization handshake 🤝
- [ ] Go to definition 🔍
- [ ] Hover documentation 📚
- [ ] Autocomplete ✨
- [ ] Diagnostics (errors & warnings) 🚨
- [ ] Rename refactoring ✏️
- [ ] Workspace symbols 🗂️
- [ ] And more, as we *lsgo* further...

---

## 🛠️ Installation

### From source
```bash
git clone https://github.com/fr13nd230/lsgo.git
cd lsgo
go build -o lsgo cmd/lsgo/main.go
```

### Using go install
```bash
go install github.com/fr13nd230/lsgo/cmd/lsgo@latest
```

---

## 🔌 Editor Setup

### Neovim (with nvim-lspconfig)
```lua
require'lspconfig'.lsgo.setup{}
```

### Zed
Add to your `settings.json`:
```json
{
  "lsp": {
    "go": {
      "binary": {
        "path": "/path/to/lsgo",
        "arguments": []
      }
    }
  }
}
```

### VS Code
(Coming soon — contributions welcome!)

---

## 🤝 Contributing

> *"Alone we can do so little; together we can do so much."* — Helen Keller

We'd love your help! This project is a **learning playground** as much as a tool.  
Whether you're an LSP veteran or a Go newbie, you belong here.

### 🧭 Good Practices Checklist

- [ ] **Issues first** — If you're fixing a bug or adding a feature, please open an issue first. Let's talk about it!
- [ ] **Branch from `main`**, never push directly.
- [ ] **PR naming** — If your PR fixes issue #42, name it `fix: #42 - brief description`.  
  This helps us track what belongs where.
- [ ] **Commit messages** follow the [Conventional Commits](https://www.conventionalcommits.org/) style:  
  `type: description`  
  Examples:
  - `feat: add go-to-definition handler`
  - `fix: handle nil receiver in hover`
  - `docs: update readme with emoji guidelines` 😉
  - `test: increase coverage for symbol parsing`
- [ ] **Tests are mandatory** — New code must come with tests. We aim for **≥80% test coverage**.
- [ ] **Run `go test ./...`** and make sure everything is green before opening a PR.
- [ ] **Keep it fun** — This is a side project, not a chore.

---

## 🧪 Testing

```bash
go test ./... -cover
```

We use the standard `testing` package. If you're writing a new feature, write the test first (TDD style) or at least alongside it.  
We're not monsters. 🦄

---

## 📦 Project Structure

```
.
├── cmd/            # Main entrypoints
├── internal/       # Private packages (LSP core, handlers, etc.)
├── pkg/            # Public packages (if any)
├── testdata/       # Fixtures for integration tests
├── .github/        # CI, issue templates, etc.
└── README.md       # You are here 🌸
```

---

## 🧑‍🎨 Contributors

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- This will be auto-generated once we set up the bot -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

We use [All Contributors](https://allcontributors.org/) — every contribution counts, be it code, docs, design, or ideas.

---

## 📄 License

MIT — do what you want, just don't blame us. 😄

---

## 🧃 Final Words

> *"The best way to predict the future is to implement it."* — David Heinemeier Hansson (adapted)

So let's *lsgo*.  
Fork it. Clone it. Break it. Fix it. Make it yours.

```bash
git clone https://github.com/fr13nd230/lsgo.git
cd lsgo
go run cmd/lsgo/main.go
```

**Ready? Set? Lsgo!** 🚀