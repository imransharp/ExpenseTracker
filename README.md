# Expense Tracker

A web application to track personal expenses and manage your budget.

## Features

- User authentication (login/register)
- Add expenses with amount, category, date, description
- View all expenses in a table
- Filter expenses by date range
- Filter expenses by category
- See total spending amount

## Tech Stack

- .NET Core 8
- Razor Pages
- Entity Framework Core
- SQL Server / SQLite
- Bootstrap (CSS)

## How to Run

1. Clone this repository
2. Open in Visual Studio
3. Run Package Manager Console: `Update-Database`
4. Press F5 to run
5. Go to http://localhost:5000
6. Register and start adding expenses!

## Project Structure

- `Pages/` - Web pages (HTML + C# code)
- `Models/` - Data models (Expense, User)
- `Data/` - Database context
- `wwwroot/` - Static files (CSS, JS)

## What I Learned

- Building Razor Pages applications
- Entity Framework Core for database operations
- Authentication and authorization
- LINQ queries
- Filtering and sorting data
- Bootstrap for UI

## Future Improvements

- Export expenses to CSV
- Monthly budget tracking
- Charts and graphs
- Multiple currencies
- Mobile app version
