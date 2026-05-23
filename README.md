# Secret Message Decoder

A Python project that extracts encoded coordinate data from a published Google Document and reconstructs a hidden message visually using a 2D character grid.

## Features

- Fetches live data from a published Google Docs URL
- Parses HTML tables using BeautifulSoup
- Dynamically builds a coordinate grid
- Reconstructs hidden text messages
- Simple and beginner-friendly Python project

---

## Technologies Used

- Python
- Requests
- BeautifulSoup4

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/secret-message-decoder.git
```

Move into the project folder:

```bash
cd secret-message-decoder
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Usage

Run the script:

```bash
python main.py
```

---

## Example Output

```bash
HELLO
WORLD
```

---

## How It Works

The script:

1. Sends a request to a published Google Docs page
2. Extracts table rows containing:
   - X coordinate
   - Character
   - Y coordinate
3. Stores all points
4. Creates a dynamic grid based on maximum coordinates
5. Places characters into their correct positions
6. Prints the decoded hidden message

---

## Future Improvements

- Add GUI visualization
- Export decoded message to text file
- Add error handling for invalid tables
- Support different input formats
- Convert into a reusable package/API

---

## License

This project is licensed under the MIT License.
