# Student Portal

Keeping student records in scattered spreadsheets gets messy fast. Student Portal keeps them in one place, so you can find any student in seconds and see how the class is doing at a glance.

![Student Portal records page with class stats and the student directory](docs/screenshot.png)

## What you can do

- **Manage records:** add, view, edit and delete students
- **Find students fast:** search by name or student ID
- **Sort** by name, ID or grade
- **See the big picture:** total students, average grade and how many are passing
- **No bad data:** entries are validated and duplicate student IDs are blocked
- **Use it anywhere:** works on desktop and mobile

## Tech Stack

- **Frontend:** HTML and CSS
- **Backend:** PHP
- **Database:** MySQL with PDO
- **Testing:** PHP and Python

## Quick Start

With PHP 8.3 or newer installed, run this command from the project folder:

```bash
php -S localhost:8080 -t app
```

Open [Student Portal](http://localhost:8080/view.php) in your browser.

The app starts with fictional sample records. Demo changes are stored in your browser session, and you can restore the sample records at any time.

## Setup and Testing

See the [setup guide](docs/setup.md) for MySQL configuration, Docker deployment, and test commands.

## License

MIT, see [LICENSE](LICENSE).

---

[GitHub](https://github.com/lorris02) • [Portfolio](https://jonathanilori.com/) • [Email](mailto:ilorijonathan947@gmail.com)
