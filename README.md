# E-Commerce Product File Handling System

A Python project for managing e-commerce product data across multiple file formats (CSV, JSON, and TXT) with support for loading, updating, and saving product information using SKU (Stock Keeping Unit) as a unique identifier.

---

## Project Overview

This project implements a file handling pipeline for managing product information in an e-commerce platform. It demonstrates reading and writing data across multiple file formats, organizing records by SKU, and persisting updates back to disk.

### Core Operations

* **Load** – Read sales data (CSV), product details (JSON), and product descriptions (TXT)
* **Update** – Add or modify records for new or existing products by SKU
* **Save** – Write all changes back to their respective file formats

---

## Project Structure

```text
ecommerce-file-handling/
│
├── mainfolder/
│   ├── sales_data.csv
│   ├── product_details/
│   │   └── details_<SKU>.json
│   └── product_descriptions/
│       └── description_<SKU>.txt
│
├── Sales_Data_Prediction_Using_Regression.ipynb
├── requirements.txt
└── README.md
```

---

## Pipeline & Methodology

### 1. Setup & Load Data

Imported required libraries:

```python
import os
import glob
import zipfile
import json
import csv
import pandas as pd
```

Implemented `load_data(main_folder)` to:

* Load `sales_data.csv` into a dictionary: `SKU → [quantities]`
* Load all `details_<SKU>.json` files into a dictionary: `SKU → {product details}`
* Load all `description_<SKU>.txt` files into a dictionary: `SKU → "description"`

---

### 2. Update Data

Implemented separate update functions:

| Function                       | Purpose                                                 |
| ------------------------------ | ------------------------------------------------------- |
| `update_sales_data()`          | Adds quantities for existing SKU or creates a new entry |
| `update_product_details()`     | Updates product details or creates a new product        |
| `update_product_description()` | Replaces or adds product descriptions                   |
| `update()`                     | Master function that combines all updates               |

---

### 3. Save Data

Implemented `dump_data()` to save all modified data back to disk.

Outputs:

* `sales_data.csv`
* `product_details/details_<SKU>.json`
* `product_descriptions/description_<SKU>.txt`

The function automatically creates output directories if they do not exist.

---

## Skills Demonstrated

* Python File Handling
* CSV Processing
* JSON Processing
* Text File Operations
* Dictionary Manipulation
* Modular Programming
* Data Persistence
* Jupyter Notebook Development

---

## Prerequisites

* Python 3.8+
* Jupyter Notebook or JupyterLab

---

## Installation

```bash
# Clone the repository
git clone https://github.com/sumayajitroy/Sales_Data_Prediction_Using_Regression.git

# Navigate to the project directory
cd Sales_Data_Prediction_Using_Regression

# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook Sales_Data_Prediction_Using_Regression.ipynb
```

---

## Configuration

Update the `main_folder_address` variable in the notebook to point to your local `mainfolder` path.

Alternatively, place `mainfolder` in the project directory and run the notebook directly.

---

## Dependencies

See `requirements.txt` for the complete list of required packages.

---

## Author

**Sumayajit Roy**

---

## License

This project is intended for educational purposes.
