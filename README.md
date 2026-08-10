# SubDomainizer — retained fork

[![Python](https://img.shields.io/badge/Python-legacy%203.x-3776AB?logo=python&logoColor=white)](#compatibility)
[![Upstream](https://img.shields.io/badge/upstream-nsonaniya2010%2FSubDomainizer-555555)](https://github.com/nsonaniya2010/SubDomainizer)

> **Provenance:** this repository is an upstream-derived fork/snapshot of [nsonaniya2010/SubDomainizer](https://github.com/nsonaniya2010/SubDomainizer), originally authored by Neeraj Sonaniya. It is retained for historical use and local experimentation and is **not presented as original badBANANA research**.

SubDomainizer extracts subdomains, cloud-storage endpoints, and candidate secrets from webpages, linked JavaScript, GitHub content, or local folders. The original project combines pattern matching and entropy-oriented heuristics to surface material worth manual review.

The original screenshots are intentionally preserved below.

---

## Original project screenshots

![SubDomainizer](https://i.imgur.com/x3XSamk.png)

![Sub2.0](https://i.imgur.com/TvVKabs.png)

---

## What it can surface

- subdomains found in pages and JavaScript
- Amazon S3 and CloudFront endpoints
- DigitalOcean Spaces
- Microsoft Azure storage references
- Google Cloud storage references
- DreamHost and RackCDN references
- candidate secrets based on keyword/entropy heuristics
- Subject Alternative Names from discovered hosts
- findings from local file/folder scans
- optional GitHub-backed searching when supplied a token

Candidate-secret output is heuristic and can contain false positives. Treat it as triage, not proof that a credential is valid or exposed.

---

## Compatibility

This fork retains an older dependency set, including historical versions of `requests`, `beautifulsoup4`, `tldextract`, and related packages. For reproducible legacy use, install it in an isolated virtual environment rather than into a system Python environment.

This repository should not be interpreted as a claim that every dependency remains appropriate for new production tooling in 2026. The canonical upstream project should be checked before adopting the tool for new work.

---

## Quick install

Clone **this fork**:

```bash
git clone https://github.com/GnomeMan4201/SubDomainizer.git
cd SubDomainizer
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Fast smoke check:

```bash
python SubDomainizer.py -h
```

That verifies the CLI can import and start in the current environment. It does not test live targets, GitHub authentication, cloud-provider behavior, or secret-detection accuracy.

---

## Usage

| Short | Long | Description |
|---|---|---|
| `-u` | `--url` | URL to inspect for domains/subdomains and related findings |
| `-l` | `--listfile` | File containing URLs to scan |
| `-o` | `--output` | Save primary results to a file |
| `-c` | `--cookie` | Send supplied cookies with requests |
| `-cop` | `--cloudop` | Save cloud-service findings to a file |
| `-d` | `--domains` | Restrict discovery to supplied base domains/TLD scope |
| `-g` | `--gitscan` | Enable GitHub searching |
| `-gt` | `--gittoken` | GitHub API token used with GitHub search |
| `-gop` | `--gitsecretop` | Save GitHub candidate-secret findings |
| `-k` | `--nossl` | Disable TLS certificate verification |
| `-f` | `--folder` | Scan a local folder tree |
| `-san` | `--subject_alt_name` | Find Subject Alternative Names (`all` or `same`) |
| `-h` | `--help` | Show CLI help |

### Examples

```bash
python SubDomainizer.py -u https://www.example.com
python SubDomainizer.py -l list.txt
python SubDomainizer.py -u https://www.example.com -o output.txt
python SubDomainizer.py -f ./collected-js -d example.com
```

GitHub-backed scanning requires a token:

```bash
python SubDomainizer.py \
  -u https://www.example.com \
  -o output.txt \
  -gt "$GITHUB_TOKEN" \
  -g
```

Keep tokens out of committed files and shell transcripts that will be shared.

---

## Subject Alternative Name modes

- `all` — include all discovered domains/subdomains from SAN data
- `same` — limit SAN findings to the relevant domain scope

---

## Original cookie-comparison screenshots

These upstream screenshots are retained because they demonstrate the original project's authenticated-vs-unauthenticated behavior.

**Without cookies:**

![BeforeCookies](https://i.imgur.com/v7igAId.png)

**With cookies:**

![AfterCookies](https://i.imgur.com/QKY09mx.png)

---

## Verification model

For this retained fork, the minimum reproducibility bar is intentionally modest:

```bash
python -m py_compile SubDomainizer.py
python SubDomainizer.py -h
```

A green smoke check means the current checkout imports/compiles and exposes its CLI under the tested Python environment. It does **not** establish accuracy against live websites, cloud services, GitHub search, or secret-detection results.

---

## Upstream attribution

Original project and canonical documentation:

- [nsonaniya2010/SubDomainizer](https://github.com/nsonaniya2010/SubDomainizer)
- original author: Neeraj Sonaniya / `@neeraj_sonaniya`
- original license: MIT; see [LICENSE](LICENSE)

Donation and social links in older revisions belong to the upstream author. This fork does not republish them as though they belonged to GnomeMan4201.

---

## Scope

Use against content, repositories, and systems you are authorized to inspect. Results are discovery signals requiring verification; a matched string is not automatically a live credential, exploitable bucket, or takeover condition.
