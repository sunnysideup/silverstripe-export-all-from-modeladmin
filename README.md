# Silverstripe Export All From Model Admin module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-export-all-from-modeladmin.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-export-all-from-modeladmin)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-export-all-from-modeladmin/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-export-all-from-modeladmin/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-export-all-from-modeladmin/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-export-all-from-modeladmin?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/export-all-from-modeladmin/version)](https://packagist.org/packages/sunnysideup/export-all-from-modeladmin)
[![License](https://poser.pugx.org/sunnysideup/export-all-from-modeladmin/license)](https://packagist.org/packages/sunnysideup/export-all-from-modeladmin)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/export-all-from-modeladmin/d/monthly)](https://packagist.org/packages/sunnysideup/export-all-from-modeladmin)


## TL;DR

There are a number of ways to increase the export capabilities from the CMS. 

### Add to specific Model Admin

You will need to add the trait to any modeladmin:

```php

use Sunnysideup\ExportAllFromModelAdmin\ExportAllFromModelAdminTrait;
class MyModelAdmin extends ModelAdmin
{
    use ExportAllFromModelAdminTrait;

    //...
}

```

#### Excluding / adding fields

If there are any fields that you would like to add / exclude from the full set of data then you can
use the following code:

##### To exclude

```php

class MyModelToExport extends DataObject
{
    //... some example fields listed here...
    private static $fields_to_exclude_from_export = [
        //...
        'Priority',
        'MenuTitle',
        'MetaTitle',
        'MetaDescription',
        'CanViewType',
        'CanEditType',
        'Version',
        'ExtraMeta',
        'ShowInMenus',
        'ShowInSearch',
        'Sort',
        'HasBrokenFile',
        'HasBrokenLink',
        'ReportClass',
        //...
    ];
    //...
}
```

##### To include

You can edit the specific class and add fields like this: 

```php
class MyModelToExport extends DataObject
{
    //... some example fields listed here...
    public function getFieldsToIncludeInExport(): array
    {
        return [
            'MyDBField1' => 'Better Name',
            'MyDBField2' => 'Something else',
            'MyHasOneRelation' => function($rel) {return $rel->AnotherTitle();},
            'MyManyRelation' => function($rels) {return implode(',', $rels->columnUnique('Foo'));},
        ]
    }
    //...
}
```

### Adding Export Button to GridField

```php
use Sunnysideup\ExportAllFromModelAdmin\ExportAllCustomButton;
//...
$gridField->getConfig()->addComponent(new ExportAllCustomButton('buttons-before-left'));
//...

```

You can set all sorts of export custom fields for any class.

### Setting export all to specific classes

These will be added to any modeladmins or other gridfields where an export button is already present for the class. 

The wildcard `*` means that all the fields are exported. 

Fields are defined as `db`, `casted`, `has_one`, `has_many`, `many_many` and `belongs_many_many`

```yml

Sunnysideup\ExportAllFromModelAdmin\ExportAllCustomButton:
  custom_exports:
    Foo\Bar\Class1: '*'
    Foo\Bar\Class2: '*'
    SilverStripe\Security\Member:
      Created: 'Created'
      LastEdited: 'LastEdited'
      Name:
        - 'Salutation.Title'
        - 'FirstName'
        - 'Surname'

```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/export-all-from-modeladmin
```

### Configuration



In the `_config` folder you will find the `export-all-from-modeladmin.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `export-all-from-modeladmin.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
