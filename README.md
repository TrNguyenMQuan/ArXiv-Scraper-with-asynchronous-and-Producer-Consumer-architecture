# ArXiv Scraper (Lab 1 Project - 23120342)

This project contains a high-performance, asynchronous scraper for collecting data from arXiv and Semantic Scholar, built for the Introduction to Data Science course.

The scraper is built using an `asyncio` Producer-Consumer architecture to maximize I/O throughput and is benchmarked on Google Colab.

## 1. Project Structure
```
└── 📁23120342
    └── 📁src
        ├── 23120342.ipynb
        ├── requirements.txt
    ├── README.md
    └── Report.tex
```
This describe structure on local. When run on Google Colab via upload file directly both `23120342.ipynb` and `requirements.txt` will in root folder is `/content`
## 2. Environment Setup

### 2.1 Python Version
**Python 3.10 (or newer)**. The default Google Colab environment is fully compatible.

### 2.2 Key Libraries
- aiohttp: For asynchronous HTTP requests.

- aiofiles: For asynchronous file I/O.

- psutil: For monitoring memory footprint.

- nbformat: (Required by Google Colab/Jupyter to run notebooks).

## 3. How to Run the Scraper
The scraper supports two execution methods: via Jupyter Notebook (recommended for Colab) or as a standalone Python script.

### 3.1 Run via Notebook (23120342.ipynb)
This is the primary method, used for benchmarking on Google Colab.
#### Step 1: Open the Notebook on Google Colab
1. Go to [Google Colab](https://colab.research.google.com)
2. Click **File → Upload notebook**
3. Select `23120342.ipynb` from local `23120342/src/` folder

**Result**: The notebook will open in Colab. The file path will be `/content/23120342.ipynb`
#### Step 2: Install Dependencies
Add a **new cell at the beginning** of the notebook and run:
```python
# Install required libraries
!pip install -q aiohttp aiofiles psutil nbformat
```

**Alternative**: If you uploaded `requirements.txt` to the Colab session:
```python
!pip install -r requirements.txt
```
#### Step 3: Configure Scraping Parameters
**Configure parameters**: Navigate to cell: "Main Configuration". Edit the parameters as required:
```python
# --- Input Parameters for ArXiv ID ranges ---
START_YEAR_MONTH = "2407"  # e.g., "2407" for July 2024
START_ID = 14262           # e.g., 14262 for 2407.14262
PERFORMANCE_ID = 14761     # The last ID to scrape

# --- Parameters for Scraping Rate & Parallelism ---
MAX_ARXIV_WORKERS = 15     # Parallelism: Number of concurrent workers
MAX_DOWNLOAD_WORKERS = 10  # Scraping Rate: Max simultaneous downloads
```
#### Step 4: Run the Notebook
- From the menu, select "Runtime" > "Run all".
- Logs will print in the output of cell: "Main Execution Runner"
- Scraped data will be saved to `/content/23120342/` (the `OUTPUT_DIR`)

4. **Extract `zip` file from Google Colab:**
To download the output folder, add a **new cell at the end** and run:
**Run code below:**
```python
import shutil
from google.colab import files
output_folder_to_zip = OUTPUT_DIR # 'crawled_data_final'
zip_filename = f"{output_folder_to_zip}.zip"
shutil.make_archive(output_folder_to_zip, 'zip', output_folder_to_zip) #Zip the folder
files.download(zip_filename) #Download zip file
```

### 3.2 Run via Python Script on Local Machine (e.g., `main.py`)

#### Step 1: Set Up Local Environment

**Prerequisites:**
- Python 3.10 or newer
- Git (optional, for cloning)

**Installation:**
```bash
# Navigate to the project directory
cd path/to/23120342/src

# Install dependencies
pip install -r requirements.txt
```

#### Step 2: Convert Notebook to Script (Optional)

If you only have the `.ipynb` file, convert it to a Python script:
```bash
jupyter nbconvert --to script 23120342.ipynb
# This creates: 23120342.py
```

#### Step 3: Run the Script

**Option 1: Run the converted script directly**
```bash
python 23120342.py
```
**Option 2: Run a custom script with arguments (if `main.py` exists)**
_Note: The script `main.py` is not provided in this submission; the primary source is the .ipynb file. This is a hypothetical example._
**Usage:**
```bash
python src/main.py \
    --start_id 14262 \
    --end_id 14761 \
    --year_month 2407 \
    --parallel 15 \
    --rate 10
```
**Parameters**
| Argument | Description | Corresponds to (in Notebook)|
|-----|-----|-----|
|`--start_id` |The first arXiv ID number (e.g., 14262) | `START_ID`|
|`--end_id` | The last arXiv ID number (e.g., 14761) | PERFORMANCE_ID |
| `--year_month` | The target year and month (e.g., 2407) | START_YEAR_MONTH |
| `--parallel` | Number of concurrent workers (Parallelism) | `MAX_ARXIV_WORKERS` | 
| `--rate` | Max simultaneous downloads (Scraping Rate) | MAX_DOWNLOAD_WORKERS |

## 4. Output Structure
This is a example of scraped paper:
```
└── 📁2407-14262
    └── 📁tex
        └── 📁2407.14262v1
            ├── paper.tex
            ├── refs.bib
    ├── metadata.json
    └── references.json
```
## 5. Features
**Entry Discovery**
- Automatic ID generation
- arXiv API verification

**Source Download**
- Downloads all available versions
- Detects PDF-only papers and skips them

**Extraction**
- Extracts .tex and .bib files only
- Removes all image files (png, jpg, pdf, eps, svg)

**Metadata Extraction**
- Paper Title
- Authors
- Submission date
- Revision dates
- Publication Venue

**Reference Extraction (Semantic Scholar)**
- Extracts reference metadata
- Filters references with valid externalIds.ArXiv
- Saves structured JSON

**Benchmarking**
- Total runtime
- Runtime per paper
- RAM usage
- Disk usage
- Output size

Tested on Google Colab CPU-only, per assignment requirements.

## 6. Error Handling
8. Error Handling

The scraper includes:
- Retry mechanism for network failures
- Automatic handling of rate limits (429 errors)
- PDF-only detection
- Corrupted archive detection
- Logging for missing data or broken versions

## 7. Notes & Limitations
- Some arXiv papers are PDF-only (no LaTeX source available)

- Semantic Scholar may miss references for newly published papers

- Some references have no arXiv ID and must be excluded (as required)

- Rate limits may slow down scraping large ID ranges

- If run code through local machine recommend should reduce `MAX_DOWNLOAD_WORKERS` and `MAX_ARXIV_WORKERS`

## 8. Demo Video
Watch [Video Demo](https://youtu.be/feb0xgHxhjs) for know more about run project as notebook file on Google Colab

## 9. Author
Student: Trần Nguyễn Minh Quân
Student ID: 23120342
Course: Introduction to Data Science – Lab 1
Instructor: Huỳnh Lâm Hải Đăng