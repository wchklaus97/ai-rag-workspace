# AI RAG agent workspace

This repository is a **navigational hub** only. It has no application code. Use it to find the right repo and the live field guide.

## Repositories

| Project | What it is | Link |
|--------|------------|------|
| **Field guide (static site)** | Models, RAG stack notes, and documentation | [ai-rag-agent-guide-site](https://github.com/wchklaus97/ai-rag-agent-guide-site) |
| **Streamlit RAG + KB** | Internal knowledge-base assistant, embeddings, `kb_rag` | [internal-kb-assistant](https://github.com/wchklaus97/internal-kb-assistant) |
| **Rust agent CLI** | `rust-ai-agent` – terminal-oriented agent and tooling | [rust-ai-agent](https://github.com/wchklaus97/rust-ai-agent) |
| **Monorepo (lab)** | Combined tree: CLI + Streamlit + field guide + agent docs in one clone | [rag-starter](https://github.com/wchklaus97/rag-starter) |

**Live field guide (GitHub Pages):** [https://wchklaus97.github.io/ai-rag-agent-guide-site/](https://wchklaus97.github.io/ai-rag-agent-guide-site/)

## Suggested first steps

1. Open the **field guide** in the browser (link above) for orientation and model lists.
2. For hands-on RAG, clone **internal-kb-assistant** and follow its `README` (e.g. `uv sync`, then run the app).
3. For the Rust side, clone **rust-ai-agent** and use `cargo` as documented there.

## Where to edit (avoid drift)

- **Source of truth for shipping changes:** the three product repositories above (each has its own PRs and `main`).
- The **[rag-starter](https://github.com/wchklaus97/rag-starter)** monorepo is the **all-in-one clone**; sync changes into the three product repos when you ship. **Do not** assume it matches them unless you have just copied or re-split.

## New GitHub Pages projects

If you add a site that uses the “workflow” build type, create the GitHub Pages site **once** (e.g. `gh api -X POST repos/OWNER/REPO/pages` with `{"build_type":"workflow"}`) if `GITHUB_TOKEN` in Actions cannot create the site. After that, the usual Pages workflow is enough.

---

*This hub exists so there is a single obvious bookmark for “everything in this experiment.”*
