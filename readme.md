# PhpSpreadsheet Tutorial (Import & Export Excel)

A plain **PHP/MySQL** tutorial project demonstrating Excel **import and export** with the [PhpSpreadsheet](https://github.com/PHPOffice/PhpSpreadsheet) library: upload a spreadsheet to import products into MySQL, and export the products table back to an `.xlsx` file.

> This repository is a fork kept for learning/reference.

## What's included

- **Import** — `index.php` provides the upload form and `import_process.php` reads the uploaded spreadsheet with PhpSpreadsheet and inserts rows into the database. A sample file (`1618606873.xlsx`) is included.
- **Export** — `products_export.php` generates an Excel file of the products table for download.
- **Database** — MySQL schema in `phpspreadsheet.sql`.
- **Assets** — CSS/JS for the upload page under `assets/`.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP |
| Excel | `phpoffice/phpspreadsheet` ^1.17 (Composer) |
| Database | MySQL (`phpspreadsheet.sql`) |

## Getting started

### Requirements

- PHP with the extensions PhpSpreadsheet needs (zip, xml, mbstring, gd)
- Composer
- MySQL
- A web server (Apache/XAMPP or PHP's built-in server)

### Installation

```bash
git clone https://github.com/mohamedelfert/PHPSpreadSheet_tuto.git
cd PHPSpreadSheet_tuto

composer install
```

1. Create a MySQL database and import `phpspreadsheet.sql`.
2. Set your database credentials in the connection code used by `import_process.php` / `products_export.php`.
3. Serve the project root, for example:

```bash
php -S localhost:8000
```

Open `http://localhost:8000`, upload the sample `.xlsx` to import products, and use the export page to download them again as Excel.
