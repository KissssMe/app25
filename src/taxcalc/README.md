# Tax Calculator Module

## Overview

This module calculates product tax based on category.

## Tax Rate Configuration

| Category | Tax Rate | Description |
|----------|----------|-------------|
| `food` | 9% | Food and beverages |
| `book` | 0% | Books and publications (tax exempt) |
| `electronics` | 13% | Electronic devices |
| `medicine` | 0% | Pharmaceutical products (tax exempt) |
| `luxury` | 20% | Luxury goods |
| *default* | 6% | All other categories |

## Usage

```python
from src.taxcalc import calculate_tax, calculate_total

tax = calculate_tax(100, "food")      # Returns 9.0
total = calculate_total(100, "food")  # Returns 109.0
```

## API

### `calculate_tax(amount, category)`

Calculate tax amount for a product.

- `amount`: Product price in dollars
- `category`: One of `food`, `book`, `electronics`, `medicine`, `luxury`, or other

Returns: Tax amount

### `calculate_total(amount, category)`

Calculate total price including tax.

Returns: Total price (amount + tax)

