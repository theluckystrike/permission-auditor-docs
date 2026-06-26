# permission-auditor-docs

MkDocs Material documentation site for the
[`permission-auditor`](https://crates.io/crates/permission-auditor) Rust
crate — audit Chrome extension permissions and host match-patterns for risk:
score every API token, flag broad host access, and explain what each
permission can do. Zero-dependency.

**Live docs:** <https://theluckystrike.github.io/permission-auditor-docs/>

The crate is the risk-scoring layer behind the
[**zovo.one** Chrome-extension security scanner](https://zovo.one/).

## Build locally

```bash
pip install -r requirements.txt
mkdocs serve
# → http://127.0.0.1:8000
```

## Publish

The site is built and deployed automatically by GitHub Actions
(`.github/workflows/ci.yml`) on every push to `main`. GitHub Pages serves the
build artifact directly (Pages build type = workflow).
