# controller.class.php

This class defines all attributes and methods that are necessary for the Controller.

This class is instantiated as

    $c=new controller();
    $c->startApp();

so the usage of attributes is like

    $c->datim

## attributes

### public

- datim
- datetoday
- config (array)

### private

---

## methods
### public

#### startApp() 

- initialize datim and datetoday
- readConfig

### private

#### readConfig

- read and convert to array config.yaml.php
