For details on scheduling, see the [Release Cycle Planning Guidelines](https://github.com/bolt/bolt/wiki/%5BRelease-Process%5D-Release-Cycle-Planning-Guidelines)

## Bolt 3.3

### Estimated Dates

| Window   | Open (09:00 UTC)  | Close (midnight UTC)  |
|----------|-------------------|-----------------------|
| Feature  | n/a               | 11 December 2016      |
| Bug Fix  | 12 December 2016  | February 2017         |
| Release  | February 2017     | n/a                   |

### Proposed Features

- 

### Approved Features

* Refactor / Improvement of mapping, move to Mapping class rather than array (@rossriley) **[in progress]**
* Configuration loading (@GawainLynch)
* Stack & file UIs remote filesystems compatibility (@CarsonF)
* Migrate filesystem urls to use Symfony Assets instead of our ResourceManager (@CarsonF)
* Fixes to new content search (@rossriley)

# Future releases

## Bolt 3.4

### Estimated Dates

| Window   | Open (09:00 UTC)  | Close (midnight UTC)  |
|----------|-------------------|-----------------------|
| Feature  | n/a               |                       |
| Bug Fix  |                   |                       |
| Release  |                   | n/a                   |

### Proposed Features

* Introduce new relation/taxonomy definition syntax (@rossriley)
* Translations phase I (@GawainLynch)
* Log deprecations to Symfony Profiler (maybe PHPUnit too) (@CarsonF)

### Approved Features

* Dynamic Named Repeater Blocks (@rossriley)
* Replace `$app['storage']->getContent` with new storage engine version (@rossriley)
* Replace legacy search with new storage engine version (@rossriley)
* Configuration phase II (@GawainLynch & @CarsonF)
* New Base-2017 theme (@Bob)
* Create users via invitation Feature request (#4555/ @Gawainlynch)
* Re-ordering records in the backend via Drag'n'Drop (@Sahassar)
* Allow for Contenttypes with only one record (Singletons) (@Sahassar)

## Bolt 3.5

### Estimated Dates

| Window   | Open (09:00 UTC)  | Close (midnight UTC)  |
|----------|-------------------|-----------------------|
| Feature  | n/a               |                       |
| Bug Fix  |                   |                       |
| Release  |                   | n/a                   |

### Proposed Features

* Backend UI refactor: Splitting 'structural' and 'visual' CSS, Updating to Bootstrap 4, allowing backend themes (@bobdenotter and others) See: https://github.com/bolt/bolt/issues/6229

### Approved Features

* 

# Previous:

## Bolt 3.0

### Dates

| Window       | Open (09:00 UTC)  | Close (midnight UTC)  |
|--------------|-------------------|-----------------------|
| Feature      | 04 June 2015      | ~~13 September 2015~~ |
| Bug Fix      | 14 September 2015 | ~~11 October 2015~~   |
|              |                   | ~~06 December 2015~~  |
|              |                   | 14 February 2016      |
| Release      | 15 February 2016  | n/a                   |

### Proposed Features

### Approved Features

* TaxonomyType object (@rossriley) **[complete]**
* ContentType object (@rossriley) **[complete]**
* EntityManager (@rossriley) **[complete]**
* QueryBuilder queries (@rossriley & @GawainLynch) **[complete]**
* Controller, Request/Response refactor (@CarsonF & @GawainLynch) **[complete]**
* Refactoring Widgets (@bobdenotter) **[complete]**
* New extension model (@CarsonF & @GawainLynch) **[complete]**

## Bolt 3.1

### Estimated Dates

| Window   | Open (09:00 UTC)  | Close (midnight UTC)  |
|----------|-------------------|-----------------------|
| Feature  | n/a               | 17 July 2016          |
| Bug Fix  | 18 July 2016      | 21 August 2016        |
| Release  | 22 August 2016    | n/a                   |

### Proposed Features

### Approved Features

* Extend page UI refresh (@GawainLynch) **[complete]**
* Extensions Composer options (@GawainLynch) **[complete]**
* Nut command to enable, disable, and list details for a user (@GawainLynch) **[complete]**
* Improve repeaters to allow custom fields and complex internal fields to work correctly (@rossriley) **[complete]**

## Bolt 3.2

### Estimated Dates

| Window   | Open (09:00 UTC)  | Close (midnight UTC)  |
|----------|-------------------|-----------------------|
| Feature  | n/a               | 20 September 2016     |
| Bug Fix  | 21 September 2016 | 9 October 2016        |
| Release  |~~10 October 2016~~| n/a                   |
|          | 7 november 2016   | n/a                   |

### Proposed Features

### Approved Features

* Exception handling (@GawainLynch) **[complete]**
* Response caching with Symfony HTTP Proxy component (@GawainLynch) **[complete]**

