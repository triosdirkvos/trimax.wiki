# config.yaml

All configuration settings for the three main parts (Model, View, Controller) are defined in one config-file: `config.yaml.php`. 

This file is encapsulated in a `PHP` script to avoid direct reading via http. Only when opened from within TRImax, the config setting can be read. If one tries to read directly, `unauthorized` will appear on screen.

## YAML

> YAML is a human friendly data serialization standard for all programming languages. See also [YAML](http://yaml.org/).

YAML is very easy to use: 

    include("trimax/lib/yamlspyc.php");
    $data = Spyc::YAMLLoad('config.yaml');

The result is an array $config[key].
