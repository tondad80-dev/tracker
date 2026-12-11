# Paperless Markdown Ingest Python 3.15 dependency break

The Python bump was `fastrack20/paperless-markdown-ingest#18`. On 2026-12-10 the repository had 0 stars and its last push was `2026-12-10T18:03:57Z`.

## Original CI failure

The `Build Docker image` workflow in `fastrack20/paperless-markdown-ingest` run `47169689740`, job `144479309427`, failed in `Build test image` while running `pip install --no-cache-dir -r requirements.txt`.

```text
ERROR: No matching distribution found for markitdown==0.1.9
```

The same log lists `markitdown` 0.1.9 as excluded because it declares `Requires-Python >=3.10,<3.15`. That cap causes Wheelgap to report `missing` on Python 3.15. PyPI publishes a `py3-none-any` wheel for this release, and the Python 3.14 check finds it. [PyPI release metadata](https://pypi.org/project/markitdown/0.1.9/)

## Pinned inputs and Wheelgap outputs

Fetch `Dockerfile` and `requirements.txt` at each revision. Both revisions use the same `requirements.txt`, SHA-256 `4ec3cdc004d2cf53893bba02692ef6c9400cfb13b08c567a589fd3789eadf374`.

| Revision | Commit | Dockerfile SHA-256 | Base image |
| --- | --- | --- | --- |
| `main` | `0216d86ebab7cdd22ac19f8b5173113d433f8e17` | `f3aac92d81991b84eb074974a0f53f948fc093b749402c144f9840078f292131` | `python:3.14-slim` |
| Bump | `e4828e2e66d0f8cd7c96cce85d8bbdf48d4cf3d5` | `9717128b48e70166d2479f24659ecbd021fe5dd52164137facdf7c5cb3f193a9` | `python:3.15-slim` |

Run the same command beside the two files at each revision.

```sh
uvx --from wheelgap==0.19.0 wheelgap requirements.txt --dockerfile Dockerfile -t linux-x86_64 --no-build-info --color never --json
```

| Revision | Exit | Packages | Source builds | Missing | Unknown | `markitdown==0.1.9` |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| `main` | 0 | 2 | 0 | 0 | 0 | `wheel` |
| Bump | 1 | 2 | 0 | 1 | 0 | `missing` |

## Fix availability

```sh
uvx --from wheelgap==0.19.0 wheelgap requirements.txt --dockerfile Dockerfile -t linux-x86_64 --no-build-info --color never --fix
```

On 2026-12-10 the command reported zero official upgrades for the missing target. Dependabot closed the bump and `main` still uses `python:3.14-slim` with the original requirements file.
