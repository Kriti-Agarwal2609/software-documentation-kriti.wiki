This document provides instructions to use Image Sorter, a command-line tool to sort and organize images into folders by date, size, or format.

## Installation

```bash
npm install -g image-sorter
```

## Usage

```bash
image-sorter --path ./photos --sort-by date
```

### Options

| Flag        | Description                   |
|-------------|-------------------------------|
| `--path`    | Directory to scan             |
| `--sort-by` | `date`, `size`, or `format`   |
| `--dry-run` | Preview without making changes|

## Example

```bash
image-sorter --path ./vacation --sort-by format
```

Creates:

```
./vacation/
├── JPG/
├── PNG/
└── GIF/
```

## Testing

```bash
npm test
```

## Tips

- Use `--dry-run` to preview changes.
- Combine with cron for automation!