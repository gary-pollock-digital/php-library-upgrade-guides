# PHPSpreadsheet – Upgrade Guide

## 1. Overview

PHPSpreadsheet is used to read, write, and edit various spreadsheet file formats such as Microsoft Excel.

Note that PHPExcel is no longer maintained and has been superseded by PHPSpreadsheet. There is no version of PHPExcel that is compatible with PHP 8.3. Apps currently using PHPExcel will need to be updated to use PHPSpreadsheet.

## 2. Versions

- Current version (PHPSpreadsheet): 1.14.1.0
- Current version (PHPExcel): 1.8.0
- New version (PHPSpreadsheet): 5.12.0

Version 5.12.0 is the latest stable release and is compatible with PHP 8.3.

You can find a full list of releases at... [https://github.com/PHPOffice/PhpSpreadsheet/blob/master/CHANGELOG.md](https://github.com/PHPOffice/PhpSpreadsheet/blob/master/CHANGELOG.md)

## 3. New Location

The new location is... /var/www/html/libraries_php/PHPSpreadsheet/phpoffice_phpspreadsheet_5.12.0. You can find a copy of this on bravo.

## 4. Code Changes Required in Apps

Code will need to updated to point to the new library files. For example,...

```
require_once ("../../libraries_php/PHPSpreadsheet/phpoffice_phpspreadsheet_1.14.1.0/vendor/autoload.php");
```

...will become...

```
require_once ("../../libraries_php/PHPSpreadsheet/phpoffice_phpspreadsheet_5.12.0/autoload.php");
```

Some methods have been removed/replaced, so some other code changes may be required, especially when updating apps currently using  PHPExcel. 

More details of changes involved can be added here, as and when they are found. If you come across any, please let me know.
