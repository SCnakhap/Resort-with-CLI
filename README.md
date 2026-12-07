# Resort-with-CLI
This is MtBullerResort with CLI version 

# Mt Buller Resort Booking System (CLI Version)

A Java program for managing **accommodations, customers and travel packages** at the Mt Buller ski resort from the command line.

## How to Run

```bash
javac *.java
java MtBullerResort
```

## How to Use

A menu appears when the program starts. Enter a number to choose an option.

| No. | Function |
|---|---|
| 1 | Display all accommodations |
| 2 | Display available accommodations |
| 3 | Add a customer |
| 4 | List customers |
| 5 | Create a travel package |
| 6 | Choose a lift pass |
| 7 | Choose lesson fees |
| 8 | List packages |
| 9 | Save packages to a file |
| 10 | Read packages from a file |
| 11 | Quit |

### Adding a Customer (3)

Enter the customer's name, email address and skill level in order.

### Creating a Package (5)

Enter the following in order:

1. Customer ID
2. Accommodation ID
3. Duration
4. Date (`yyyy-mm-dd`)
5. Accommodation type (`Hotel` / `Lodge` / `Apartment`)

If the selected type is available, it is booked and marked as unavailable.

## Initial Data

The following data is loaded at startup:

- **Accommodations**: 3 Hotels, 3 Lodges, 4 Apartments (10 in total)
- **Customers**: Gilbert (Expert), Daniel (Beginner), Ray (Intermediate)

## Prices

| Item | Price |
|---|---|
| Lift pass (1 day) | $26 |
| Lift pass (5 days) | $200 |
| Lesson (Expert) | $15 |
| Lesson (Intermediate) | $20 |
| Lesson (Beginner) | $25 |

## Saving Data

- Select **9** to save packages to `travelpackages.dat` (using **serialization**).
- Select **10** to load the saved file and restore the previous data.
- `travelpackages.dat` is created in the folder where the program is run.

## Notes

- This program is **for learning purposes**.
