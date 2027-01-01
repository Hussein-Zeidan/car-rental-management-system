![Zeidan Car Rental Management System](docs/zeidan.svg)

A JavaFX desktop application for renting cars and managing a rental business. Customers can compare daily rates, check availability and track loyalty points. Administrators can manage the fleet, review outstanding balances and read customer feedback.

[Customer screens](#customer-screens) · [Administration](#administration) · [Source code](#source-code) · [Local setup](#local-setup)

## Customer screens

<table>
<tr><th width="38%">Sign in</th><th width="62%">Customer dashboard</th></tr>
<tr>
<td valign="top"><a href="docs/screenshots/login.webp"><img src="docs/screenshots/login.webp" width="100%" alt="Zeidan login screen with a link to create an account"></a></td>
<td valign="top"><a href="docs/screenshots/customer-dashboard.webp"><img src="docs/screenshots/customer-dashboard.webp" width="100%" alt="Customer dashboard with Bronze status, 30 points and 20 points to the next tier"></a></td>
</tr>
</table>

The dashboard shows how many points a customer needs to reach the next loyalty tier. From here, customers can rent or return a car, view past rentals, update their profile and leave feedback.

### Vehicle catalog

[![Available Cars table with vehicle photos, model years, daily rates and rental status](docs/screenshots/available-cars.webp)](docs/screenshots/available-cars.webp)

Customers can compare cars and see which ones are already rented. In this example, the Audi A4 is available at $75 per day, while the Range Rover Evoque is rented.

## Administration

- **Fleet and branches** — Add branches, register cars and update or remove vehicle records.
- **Rentals and accounts** — Review rentals across the fleet or look up one customer's history. Manage user accounts and add administrators.
- **Payments** — Compare the rental total with payments received and the remaining balance. Generate reports for all payments or a selected date range.
- **Feedback** — Review ratings and comments by car. Color-coded rows highlight low ratings.
- **Camera records** — View photos grouped by rental, payment or return. The [OpenCV capture utility](src/main/java/Utils/Camera.java) saves images locally using the event type, user ID and timestamp.

For example, a $300 rental with $225 paid leaves a $75 balance. The payments screen displays all three amounts so staff can see what is still due.

## Source code

| Package | Responsibility |
| --- | --- |
| [Views](src/main/java/Views/) | JavaFX screens for sign-in, customer rentals, administration and reports |
| [Controller](src/main/java/Controller/) | Application startup and operations for cars, branches, accounts and rentals |
| [Model](src/main/java/Model/) | Users, vehicles, insurance, rental and payment records, feedback and database access |
| [Utils](src/main/java/Utils/) | OpenCV camera capture and local image storage |

## Local setup

The project targets **JDK 24** with preview features and **JavaFX 21.0.6**. Running it locally requires a MySQL database and additional libraries.

1. Clone the project and open it as a Maven project in a Java IDE.

   ```powershell
   git clone https://github.com/Hussein-Zeidan/car-rental-management-system.git
   cd car-rental-management-system
   ```

2. Select JDK 24 and enable preview features for compilation and execution.
3. Add MySQL Connector/J, jBCrypt and the OpenCV Java bindings to the module path. Configure the matching OpenCV native library. These modules appear in [module-info.java](src/main/java/module-info.java) but are missing from the current [Maven dependencies](pom.xml).
4. Import a compatible schema into a local MySQL database named `carrentalsystem`. Check the connection settings in [Database.java](src/main/java/Model/Database.java). The repository does not include a database setup script at the root.
5. Launch [Controller.Main](src/main/java/Controller/Main.java) from the IDE. The Maven JavaFX plugin still points to the template entry point `HelloApplication`.

**Camera privacy** — The application can save webcam photos during transactions. Use demo accounts, obtain permission before capturing anyone and keep new captures out of version control.
