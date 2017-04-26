## Introduction

Kerbal Konstructs currently supports only one Type of cfg file for static objects, But it is best praktice to seperate the Model defining configuration and the placement configuration into different files. 

## Model defining config

### header 

#### Basic Settings
Entry | Function | Example |  Required | Alternative 
--- | --- | --- | --- | --- 
name | internal identification of the model | ksairracearrowpole1 | yes | can be computed out of the title
title | human readable identification | Race Arrows Pole 1 | yes | you need this in the static editor
mesh | the used 3d model | ksairracearrowpole1.mu | yes | 
category | model category in the editor  | Air-racing | no | highly recommended for better filtering
Author | Name of the models Creator | AlphaAsh | no | 
manufacturer |  | KashCorp  |no | 
description | some descition about this model | Race this way | no | recommended. 

#### Facility Default-Settings
These settings are the default values, if an model is placed later on and prefill the settings from the instance


#### unused settings
Entry | Function | Example | required
--- | --- | --- | ---
cost | price for deploying this model??? | 4000 | no
module  | unknown | Part  | no
static | unknown | true | no




## Instance Definition