## Introduction

Kerbal Konstructs currently supports only one Type of cfg file for static objects, But it is best praktice to seperate the Model defining configuration and the placement configuration into different files. 

## Model defining config

### header 

Entry | Function | Example |  Required | Alternative 
--- | --- | --- | --- | --- 
name | internal identification of the model | ksairracearrowpole1 | yes | can be computed out of the title
title | human readable identification | Race Arrows Pole 1 | no | only required, when there is no name defined, but strongly recommended
mesh | the used 3d model | ksairracearrowpole1.mu | yes | 


### instance Definition