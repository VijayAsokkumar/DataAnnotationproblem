# DataAnnotationproblem# Google Doc Grid Printer

A Python tool that reads a Google Doc containing Unicode characters and their 2D grid coordinates, then prints them to the terminal to reveal a hidden message.

## How It Works

The Google Doc contains a table with three columns: `x-coordinate`, `character`, and `y-coordinate`. This script fetches the doc, parses the table, places each character at its correct position in a 2D grid, and prints it. When rendered in a fixed-width font, the characters form uppercase letters — the secret message.

## Requirements

- Python 3.x
- `requests`
- `beautifulsoup4`

Install dependencies:

```bash
pip install requests beautifulsoup4
```

## Usage

### From a Google Doc URL

Make sure the Google Doc is set to **"Anyone with the link can view"**, then call:

```python
from solution import print_grid

print_grid("https://docs.google.com/document/d/YOUR_DOC_ID/edit")
```

### Local Testing (no URL needed)

You can test directly with hardcoded data:

```python
def print_grid_from_data(data):
    grid = {}
    max_x, max_y = 0, 0
    for x, char, y in data:
        grid[(x, y)] = char
        max_x = max(max_x, x)
        max_y = max(max_y, y)
    for y in range(max_y + 1):
        print(''.join(grid.get((x, y), ' ') for x in range(max_x + 1)))

test_data = [
    (0, '█', 0),
    (0, '█', 1),
    (0, '█', 2),
    (1, '█', 1),
    (2, '█', 1),
    (2, '█', 2),
    (3, '█', 2),
]

print_grid_from_data(test_data)
```

## Input Format

The Google Doc must follow this table structure:

| x-coordinate | Character | y-coordinate |
|---|---|---|
| 0 | █ | 0 |
| 0 | █ | 1 |
| 1 | █ | 1 |

- `(0, 0)` is the **top-left** corner
- `x` increases to the **right** (columns)
- `y` increases **downward** (rows)
- Any grid position without a specified character is filled with a **space**

## Function Reference

### `print_grid(url)`

| Parameter | Type | Description |
|---|---|---|
| `url` | `str` | Public URL of the Google Doc |

Fetches the document, parses the character grid, and prints the result to stdout.

## Example Output

Given the sample data, the grid prints the letter **F**:

```
█
█
█
```

## Notes

- The script uses `requests` to fetch the raw HTML and `BeautifulSoup` to parse the table
- The Google Doc must be publicly accessible — private docs will return an empty or login page
- Use a fixed-width font (e.g. monospace) in your terminal for the output to display correctly
