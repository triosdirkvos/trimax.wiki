# model.class.php

This class defines all attributes and methods that are necessary for the **Model**.

This class is instantiated after the Controller as

    $m=new model();
    $m->startModel($c->config);

## attributes

### public

- db ( database connector )
- config ( complete config settings )

### private

---

## methods
### public

#### read() 


### private

#### readConfig

- read and convert to array config.yaml.php
