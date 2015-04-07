# controller.class.php

This class defines all attributes and methods that are necessary for the Controller.

This class is instantiated as

    $c=new controller();
    $c->startController();

so the usage of attributes is like

    $c->datim

## attributes

### public

- datim ( ex 2015-04-07 16:03 )
- datetoday ( ex 2015-04-07 )
- includefiles (used for security when including files)
- config (array with config settings)

### private

---

## methods
### public

#### startController() 

- initialize datim :: datetoday :: includefiles
- readConfig

### private

#### readConfig

- read and convert to array config.yaml.php
