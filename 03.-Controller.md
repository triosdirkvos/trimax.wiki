# Controller

## index.php

The `Controller` is where all events (user and system) are captured; depending on the event, a certain action is taken.

All events and actions are collected in `index.php` at the highest level of the website.

## configuration

All configuration for the three main parts of the application (Model, View, Controller) is defined in one configuration file: `config.yaml`.

This configuration is loaded at the start of the application by the Controller. 

