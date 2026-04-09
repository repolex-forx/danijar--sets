# Repolex Knowledge Graph of danijar/sets

RDF knowledge graph data for [danijar/sets](https://github.com/danijar/sets), parsed by [repolex](https://repolex.ai).

> **Note**: This data is experimental and subject to change without notice.

## How to use this data

The easiest way to get started is to install the [lexq](https://github.com/repolex-ai/lexq) query tool using [uv](https://docs.astral.sh/uv/getting-started/installation/).

If you have uv installed, just copy/paste this into your terminal:

```bash
uv tool install git+https://github.com/repolex-ai/lexq
```

This installs lexq onto your system, in your user context. Verify the install:

```bash
lexq --help
```

**lexq is designed to be used primarily by LLMs in a terminal.** Start up your favorite LLM and ask it to use the lexq tool. It's that easy!

To load this repo's data:

```bash
lexq download danijar/sets
```

This will automatically download essential data files from the last parsed commit. Consult `lexq --moreinfo` for other options, including downloading multiple commits, blobs, etc.

## Data structure

All data is stored as gzip-compressed [N-Quads](https://www.w3.org/TR/n-quads/) (`.nq.gz`), a standard RDF format that can be loaded into any triplestore or graph database.

```
.
├── aggregate
│   ├── ast
│   │   └── 5e74e6497d7e44680971a881aa945bfa6c8bfde1
│   │       └── chunk-001.nq.gz
│   ├── lsp
│   │   └── 5e74e6497d7e44680971a881aa945bfa6c8bfde1.nq.gz
│   └── repolex
│       └── 5e74e6497d7e44680971a881aa945bfa6c8bfde1
│           └── chunk-001.nq.gz
├── blob
│   ├── 0a96bd4abccaf1fc781ae6312d4d5b81a927ad47.nq.gz
│   ├── 1e4669f46aa890bb0115a9e8419e4c038b262dd0.nq.gz
│   ├── 28b35d990757bef5906cb06231d3329f81704011.nq.gz
│   ├── 2fb248f66e9f693e0277b9e24e2f1e87b90bc1b5.nq.gz
│   ├── 36cc51c0ab0a2f8c8968f5f4867c325ee59ef27f.nq.gz
│   ├── 48aaed3b2726c77742f9c7a8eb76d963e24250a3.nq.gz
│   ├── 4f707c4395f57fc3a1cca0a25b44eb708b95c387.nq.gz
│   ├── 546462890ce8b3321cdb5a0b2d18e1eb2e7cc877.nq.gz
│   ├── 5538894c08f17514826cf011087c134f2cdf37bd.nq.gz
│   ├── 5b1f60fe8c3a6a55ab2aa2e44fa18aba2c015151.nq.gz
│   ├── 719c13aec67c7f7be2cc41fef8b66604d48bb8f6.nq.gz
│   ├── 788cd4407eefd5ebccba415cfaeea58663dd994f.nq.gz
│   ├── 798b922b1b74a953312a648d388613a058d9ae76.nq.gz
│   ├── 7f94d664ddbf64fdc2d18bccb2781ad3a574544e.nq.gz
│   ├── 82d53ccbf3d339f08ecc11c9659d8307c03afd3a.nq.gz
│   ├── 8cff95108975f93ba78f5cf6df73d136bbf73caf.nq.gz
│   ├── abacf033348c686edc4c1914b962475e52cf4aa5.nq.gz
│   ├── ac2994250a70eb791949e5150354f61fe72b7584.nq.gz
│   ├── ad3e4ceab296faa3ee98fb2b58e77a6093ab9d0d.nq.gz
│   ├── b1c04d2c734f5c0fc9ef278d05ecfac35af89176.nq.gz
│   ├── bea5ea16cf4df3687644c99dab5e4225aabb50cd.nq.gz
│   ├── cc8adb95032e8c5b945d2e8406426835dc5d6da5.nq.gz
│   ├── d445ba6666ff0e1d799c3899dd02b2c3a49f72fe.nq.gz
│   ├── e5dfaa61b555106e307a281537b333fed0dd360c.nq.gz
│   ├── e69de29bb2d1d6434b8b29ae775ad8c2e48c5391.nq.gz
│   ├── ec25506cacbb7e5b31b78bc39f9febe44511c5ab.nq.gz
│   └── f3fd335239126face67bcb5a5c4cfa596b15f570.nq.gz
├── branch
│   └── branch.nq.gz
├── commit
│   └── commit.nq.gz
├── dep
│   └── 5e74e6497d7e44680971a881aa945bfa6c8bfde1.nq.gz
├── filetree
│   └── 5e74e6497d7e44680971a881aa945bfa6c8bfde1.nq.gz
├── issue
│   └── issue.nq.gz
├── pr
│   └── pr.nq.gz
└── tag
    └── tag.nq.gz

15 directories, 37 files
```

| Directory | What it contains |
|-----------|-----------------|
| `blob/` | Per-file AST graphs, content-addressed by git blob SHA. Each file in the source repo gets its own graph. |
| `aggregate/ast/` | Combined AST graph per parsed commit. Merges all blob graphs for a snapshot of the entire codebase at that point. |
| `aggregate/lsp/` | Language Server Protocol enrichment: resolved symbols, definitions, references, and type information. |
| `aggregate/dataflow/` | Interprocedural data flow edges between functions and modules. |
| `aggregate/repolex/` | Combined graph (AST + LSP + dataflow) per commit. |
| `commit/` | Git commit metadata (author, date, message, parent links). |
| `branch/` | Branch metadata. |
| `tag/` | Tag metadata. |
| `filetree/` | File tree snapshots per commit (which files existed and their blob SHAs). |

## Source repository

[danijar/sets](https://github.com/danijar/sets)

---
*Parsed on 2026-04-09 by [repolex](https://repolex.ai)*
