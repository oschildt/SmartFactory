## SmartFactory

- Lightweight simple PHP library
- With many useful tools and functions
- Without overhead
- Designed based on IoC

For more details see [Presentation](https://php-smart-factory.org/smartfactory_presentation.pdf) and
[API documentation](https://php-smart-factory.org/smartfactory/).

### Requirements

- PHP 8.5+

### Installation

```
composer require "smartfactory/smartfactory"
```

**composer.json**

```
{
  ...

  "require": {
    "php": ">=8.5",
    "smartfactory/smartfactory": ">=2.2.0"
  }

  ...
}
```

### To get familiar with the SmartFactory do the following:

1. Git-clone the demo application [SmartFactoryDemo](https://github.com/oschildt/SmartFactoryDemo) and run 'composer update'.

2. Use the scripts for your database engines to create the demo database required by some examples.
  - MySQL - `database/mysql/create_database.cmd`
  - PostgreSQL - `database/postgres/create_database.cmd`
  - SQL Server - `database/mssql/create_database.cmd`
  - Oracle - `database/oracle/create_database.cmd`

3. View and study the API documentation in the folder docs or here [API documentation](https://php-smart-factory.org/smartfactory/).

4. Study the core code of the library SmartFactory.

### To start writing own application using SmartFactory

1. Git-clone the demo application [SmartFactoryDemo](https://github.com/oschildt/SmartFactoryDemo) and run 'composer update'.

2. Study the directory structure of the demo application and the code.

3. Implement your classes and functions.

4. Bind you factory functions to the interfaces in the file *initialization_inc.php* to be able to use the IoC approach for creating objects offered by the library SmartFactory.

5. Implement you business logic in the root directory or any subdirectory.

7. Implement the API request handlers for JSON or XML requests if necessary.

8. Add translation texts for your application over the *localization/edit.php* or directly into the JSON file *localization/texts.json*. Use the option *Check* to check your translations for missing translations.

## Directory Structure

```
docs
src
  SmartFactory
    Interfaces
    DatabaseWorkers
```

## Detailed description

### docs
This directory contains the documentation about classes, interfaces and functions of the library SmartFactory.

### src
This is the root directory for all classes and interfaces. The class loader is implemented based on PSR4 approach. You have no need to add additional class loader function.

### src/SmartFactory
This directory contains the core classes and interfaces of the library SmartFactory.

### src/SmartFactory/Interfaces
This directory contains the core interfaces of the library SmartFactory.

### src/SmartFactory/DatabaseWorkers
This directory contains the core classes of the library SmartFactory for working with databases.
