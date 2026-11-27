# Unit converter website

Simple self-hosted unit converting website.

Project idea based from [roadmap.sh](https://roadmap.sh/projects/unit-converter).

## Preview

<p align="center">
    <img src=".github/images/main-page.png"
    width="48%" alt="Main page">
    <img src=".github/images/result-page.png"
    width="48%" alt="Conversion result">
</p>

> [!WARNING]
> This probably should be obvious, but this project is not production-ready.

## Features
- No extra libraries (pure Python)
- Server-side rendering (SSR)
- Stateless (no cookies, no database, no sessions, no accounts, etc.)
- Input validation, including edge-case scenarios
- Test coverage

## Tech Stack
- Python 3.15+
- http.server

## Installation

Clone the repository:

```bash
git clone https://github.com/blobaRealOne/unit-converter-website.git
cd unit-converter-website
```

## Usage

**Using uv:**

```bash
uv run src/main.py
```

**Using Python:**

```bash
python src/main.py
```

Then open http://localhost:8000 in your browser.
