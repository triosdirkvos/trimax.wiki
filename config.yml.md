# config.yml

All configuration settings for the three main parts (Model, View, Controller) are defined in one config file: `config.yml` located in map ./custom. 

This file only contains non confidential config settings. 

All confidential config settings are kept in `config.php`, like connection data for database access (user and password).

## structure of $config

After reading config.yml, an array with name $config is created with 4 main sections:

- **m**: model configuration settings
- **v**: view configuration settings
- **c**: controller configuration settings
- **db**: database connection like host, databasename, user, password

## YAML

> YAML is a human friendly data serialization standard for all programming languages. See also [YAML](http://yaml.org/).

YAML is very easy to use: 

    include("trimax/lib/yamlspyc.php");
    $data = Spyc::YAMLLoad('config.yml');

The result is an array like `$config[sectionkey][configitemkey]`.
