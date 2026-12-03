# Mini E-Commerce System

A simple command-line shopping system written in Python. You can manage products (add, update, delete, view), add items to a cart, and checkout. Product data is saved in a text file, so it stays even after you close the program.

## Features

- **Add product**: auto-generated ID (`P101`, `P102`, ...), with price and stock validation
- **Update product**: change name, price and stock of an existing product
- **Delete product**: also removes the product from the cart
- **View products**: list all products with ID, price and stock
- **Add to cart**: checks that the product exists and enough stock is available
- **Checkout**: shows the order total, reduces stock and clears the cart
- **File storage**: products are loaded from and saved to `products.txt`

## Requirements

- Python 3.6 or above
- No external libraries needed (only the built-in `os` module)

## How to Run

```bash
python mini_ecommerce.py
```

## Menu

```
----- MINI E-COMMERCE SYSTEM -----
1. Add Product
2. Update Product
3. Delete Product
4. View Products
5. Add to Cart
6. Checkout
7. Exit
```

## Sample Run

```
Enter your choice: 1
Enter product name: Pen
Enter price: 10
Enter stock: 50
Product added. ID:P101 | Pen | Price:10 | Stock:50

Enter your choice: 5
Enter product ID: P101
Enter quantity: 3
Pen x3 added | Amount: 30

Enter your choice: 6
Order total:30
Pen stock left:47
```

## Data File Format

Products are stored in `products.txt`, one per line:

```
ID,Name,Price,Stock
P101,Pen,10.0,47
```

Lines that do not have exactly 4 comma-separated values are skipped when loading.

> **Note:** Because the file is comma-separated, a product name containing a comma (for example `Pen, Blue`) will break that line when it is loaded again.

## Validation Rules

| Field | Rule |
|-------|------|
| Price | Must be greater than 0 |
| Stock | Must be 0 or more (0 shows an out-of-stock warning) |
| Quantity (cart) | Must be greater than 0 and not more than available stock |
| Non-numeric input | Shows "Invalid input. Please enter valid values." |

## Project Structure

```
.
├── mini_ecommerce.py        # Main program
├── test_mini_ecommerce.py   # Unit tests (43 test cases)
├── products.txt             # Created automatically on first save
└── README.md
```

## Running the Tests

```bash
python -m unittest test_mini_ecommerce -v
```

The tests use a temporary file, so your real `products.txt` is never changed.

### What is covered

| Area | Test cases |
|------|-----------|
| ID generation | first ID, next ID, malformed IDs ignored |
| Add product | valid, file saved, ID increment, invalid price, invalid stock, zero stock warning |
| Update product | success, saved to file, not found, invalid price/stock |
| View products | empty list, listing with `:g` price formatting |
| Delete product | success, not found, removed from cart, file updated |
| Add to cart | success, accumulation, not found, invalid quantity, more than stock, exact stock |
| Checkout | empty cart, success, file saved, insufficient stock, stock reaching zero |
| Load/Save | missing file, valid file, malformed lines, save-load roundtrip |
| Main menu | exit, invalid option, non-numeric input, full flow, update and delete via menu |

## Known Limitations

- Adding the same product to the cart several times can go above available stock. This is caught at checkout ("Insufficient stock.").
- There is no cart view or remove-from-cart option.
- No user login or order history.
## Project Mentor

**Mentored by:** [Mr. Satyaprakash Sethy](https://github.com/SATYAPRAKASHSETHY)

**GitHub:** [@SATYAPRAKASHSETHY](https://github.com/SATYAPRAKASHSETHY)

**Role:** Python Mentor / Technical Guide
