Ticket/
│
├── prices/
│   ├── __init__.py
│   └── price_calculator.py
│
├── tests/
│   └── test_price_calculator.py
│
└── README.md

## Ticket Price Calculator
15 tests passed
Step 1 – Identify the bug Done

I found an incorrect age condition in price_calculator.py.

The problem was that a 13-year-old received the children's ticket price (50 SEK) instead of the adult price (100 SEK).

I corrected the age condition.

## Step 2 – Update unit tests Done
I added three missing boundary tests:
Age	Expected price
12	50 SEK
13	100 SEK
64	100 SEK

Step 3 – Fix Python imports Done


I created __init__.py inside prices and corrected the import so Python could find the calculator.

Step 4: Test results

During ran using:
py -m pytest -v


15 passed
Test results

Tests passed

15
