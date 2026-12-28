# Raasta Roadmaps — Career Roadmaps After Class 10 (Open Data)

Most students study from Class 1 to 12 and then have no clear idea what to do after Class 10. **Raasta** fixes that: step-by-step roadmaps for every major career field — what to study, which exams, how long each step takes, and what comes next.

This repository publishes the roadmap data behind the Raasta app as open data, so any student, teacher or developer can use it.

## What's inside

- `roadmaps-index.json` — the full roadmap graph index: 1,614 nodes covering 251 career roadmaps across Medical, Engineering, ITI, Law, Design, Media, Defence, Government, Commerce, Science, Arts, Agriculture, Education, Sports and more.
- Step-by-step detail pages live in [`docs/roadmaps/`](docs/roadmaps/) — starting with [Chartered Accountant (CA)](docs/roadmaps/ca.md), [MBBS (Doctor)](docs/roadmaps/mbbs.md) and [IAS / UPSC Civil Services](docs/roadmaps/ias.md) and [Advocate / Lawyer (BA LLB)](docs/roadmaps/law.md); more fields are being added in parts. Full detail (durations, eligibility, exams) also lives in the Raasta app.

## Data format

`roadmaps-index.json` is a single JSON object:

| Key | Type | Meaning |
| --- | --- | --- |
| `project` | string | Dataset name |
| `data_version` | number | Data version (currently 3) |
| `node_count` | number | Total number of nodes (currently 1,614) |
| `source` | string | Where the data comes from |
| `nodes` | array | All roadmap nodes |

Each node has exactly four fields:

| Field | Meaning |
| --- | --- |
| `id` | Unique node id (see conventions below) |
| `type` | One of `choice`, `course`, `exam`, `step`, `career` |
| `name_en` | English name |
| `name_hi` | Hindi name |

Node counts by type: 251 `career`, 508 `course`, 202 `exam`, 633 `step` and 20 `choice`.

### Id conventions

- `career.<slug>` — a career endpoint, e.g. `career.ca` (Chartered Accountant).
- `path.<slug>` — the entry course or route into a roadmap, e.g. `path.ca`.
- `<slug>.stepN` — the ordered steps of one roadmap, e.g. `ca.step1` to `ca.step6`.
- `a10.*` and `a12.*` — stream and subject choices after Class 10 and Class 12.

## How to use

Open `roadmaps-index.json` in any JSON viewer, or load it in your own project:

```python
import json
data = json.load(open("roadmaps-index.json"))
print(data["node_count"], "nodes")
careers = [n for n in data["nodes"] if n["type"] == "career"]
print(len(careers), "career roadmaps")
```

## Contributing

Corrections and new roadmaps are welcome — please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

- Wrong or outdated data? Open an issue with the **Roadmap data bug report** template.
- A career field that is missing? Use the **New roadmap request** template.
- This project follows a [Code of Conduct](CODE_OF_CONDUCT.md).

## About

Built by **Shivaluck** — Video Creator · Web Developer · App Developer.
The Raasta app code lives at [Hgfgh](https://github.com/suraj2kumar22020-png/Hgfgh).

## License

The data in this repository is released under the [MIT License](LICENSE). Please credit Raasta when you reuse it.
