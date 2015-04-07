# config.yaml

All configuration settings for the three main parts (Model, View, Controller) are defined in one config-file: `config.yaml.php`. 

This file is encapsulated in a `PHP` script to avoid direct reading via http. Only when opened from within TRImax, the config setting can be read. If one tries to read directly, `unauthorized` will appear on screen.

