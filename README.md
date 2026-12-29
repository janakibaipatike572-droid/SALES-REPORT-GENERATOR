# 📊 Python Sales Report Generator

## Description

A command-line sales reporting application developed using Python.
The project records product sales, calculates revenue, and generates
sales summaries using CSV files.

## Features

- Add product sales
- Record product quantities and prices
- Automatically calculate revenue
- Record sale dates
- View sales history
- Generate sales summaries
- Save records in CSV format
- Validate user input

## Technologies Used

- Python 3
- CSV module
- datetime module
- pathlib module

## Project Structure

```text
python-sales-report-generator/
├── main.py
├── README.md
└── .gitignore
```

The program automatically creates `sales.csv` when the first
sale is saved.

## Installation

1. Download or clone this repository.
2. Install Python 3.
3. Open the project folder.
4. Run the program.

```bash
python main.py
```

No external packages are required.

## How to Use

1. Select Add Sale.
2. Enter the product name.
3. Enter the quantity sold.
4. Enter the unit price.
5. Select View Sales to see saved records.
6. Select Generate Report to calculate total revenue.
7. Select Exit to close the application.

## Example Output

```text
=== Sales Report Generator ===
1. Add Sale
2. View Sales
3. Generate Report
4. Exit
Enter choice: 1
Enter product name: Notebook
Enter quantity: 5
Enter price: 40
Sale saved! Revenue: 200.00
```

## Sample Sales Report

```text
=== Sales Report ===
Number of sales: 1
Products sold: 5
Total revenue: 200.00
```

## Future Improvements

- Monthly sales reports
- Product inventory tracking
- Graphical dashboard
- Excel report export
- Database integration
- Decimal-based currency calculations

## Author

Your Name
