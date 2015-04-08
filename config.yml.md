# config.yml

All configuration settings for the three main parts (Model, View, Controller) are defined in one config-file: `config.yml` located in map ./custom. 

This file is encapsulated in a `PHP` script to avoid direct reading via http. Only when opened from within TRImax, the config settings can be read. If one tries to read directly, `unauthorized` will appear on screen.

This config-file is saved in the map `custom` as it contains custom-settings for a specific website. 

## YAML

> YAML is a human friendly data serialization standard for all programming languages. See also [YAML](http://yaml.org/).

YAML is very easy to use: 

    include("trimax/lib/yamlspyc.php");
    $data = Spyc::YAMLLoad('config.yaml');

The result is an array like `$config[key]`.
