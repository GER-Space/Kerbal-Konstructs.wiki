## Introduction

Kerbal Konstructs currently supports only one Type of cfg file for static objects, But it is best praktice to seperate the Model defining configuration and the placement configuration into different files.

One model can have zero or more static modules (the same type with different parameters is also supported). 

## Model defining config

example of an model defining config:

    STATIC
    {
        name = kshelipadbasic
        mesh = ksidehelipadbasic.mu
        author = AlphaAsh
        title = Basic Helipad
        category = Helipads
        manufacturer = KashCorp
        description = Helicopters pancake on it.
        cost = 25000
        DefaultLaunchPadTransform = ksidehelipadbasic_spawn
        DefaultLaunchSiteLength = 20
        DefaultLaunchSiteWidth = 20


     // optional modules
     Module {
        namespace = <ModuleNameSpace> // required
        name = <Modulename>
        parameter1 = value1
        ...
     }
     Module {
     .....
    }
    }



### header 

#### Basic Settings
Entry | Function | Example |  Required | comment
--- | --- | --- | --- | --- 
name | internal unique identification of the model | ksairracearrowpole1 | yes | no funny thinks like _ or space or slashes
title | human readable identification | Race Arrows Pole 1 | yes | you need this in the static editor
mesh | the used 3d model | ksairracearrowpole1.mu | yes | 
category | model category in the editor  | Air-racing | no | highly recommended for better filtering
Author | Name of the models Creator | AlphaAsh | no | 
manufacturer |  | KashCorp  |no | 
description | some descition about this model | Race this way | no | recommended. 
keepConvex | keep the models colliders ( compute new when missing or "no" ) | yes | no | 

#### Launchsite default settings
These are the default settings, when a model is made a launchsite. they are optional, but recommended, If you intend to use a static as an launchsite, because the spawn_transform is impossible to guess.

Entry | Function | Example |  Required 
--- | --- | --- | --- 
DefaultLaunchPadTransform | name of the launch tranform, when the facility is placed as a launchsite | ksidehelipadbasic_spawn | no
DefaultLaunchSiteLength | max length of launched vessels | 20 | no
DefaultLaunchSiteWidth | max width of launched vessels | 20 | no

#### Facility Default-Settings
These settings are the default values, if an model is placed later on and prefill the settings from the instance. These settings might be become depricated in the future. 

Entry | Function | Example |  Required 
--- | --- | --- | --- 
DefaultFacilityType | default facility type when placed | FuelTanks | no 
DefaultStaffMax | maximum count of kerbal resources | 0  | no
DefaultProductionRateMax | | 1.0 | no
DefaultScienceOMax | how much science points could be stored | 20 | no
DefaultFundsOMax | how much funds can be stored | 20000 | no
LqFMax | maximum Liquid Fuel |  5000 | no
OxFMax  |  max oxidizer |  123 | no
MoFMax  | max monopropellant |  0 | no
DefaultFacilityMassCapacity | Maximum weight of a craft to store in a Hangar | 25 | no
DefaultFacilityCraftCapacity | how many crafts a hangar can store | 2 | no

#### Instances
Instances are optional an can be moved to an own cfg file.
see: [Instance Config](https://github.com/GER-Space/Kerbal-Konstructs/wiki/Instance-Config-File-Format)