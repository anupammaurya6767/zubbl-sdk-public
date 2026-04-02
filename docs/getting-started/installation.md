# Installation

## From PyPI (Recommended)

```bash
pip install zubbl-sdk
```

## From Source

```bash
git clone https://github.com/zubbl/zubbl.git
cd zubbl
pip install -e .
```

## Requirements

- Python 3.9+
- Dependencies (installed automatically): `httpx`, `pydantic`, `python-dotenv`

## Verify Installation

```python
import zubbl
print(zubbl.__version__)
```
