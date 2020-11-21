# Additional Setup

Before your lock will respond to automations, you will need to create `input_boolean.allow_automation_execution` and a few template sensors  These are used _extensivly_ throught the project.  When Home Assistant starts up, several of lock-manager’s automations will be called, which if you have notifications on will send unnecessary notifications. The allow_automations boolean will prevent those automations from firing.  When Home Assistant is finished loading, the allow_automations should be turned on, allowing lock-manager automations to execute.

We have found the best way to add these entities and associated automations is to create a new directory in your `packages` directory called `lock_manager_additional_yaml` and add one of the following files from the repository:

<!---
[the real relative root of any fork](../blob/master/assets/lock_manager_additional_yaml/ozw.yaml)

[ozw.yaml](/../../assets/lock_manager_additional_yaml/ozw.yaml)

https://github.com/FutureTense/lock-manager/blob/master/assets/lock_manager_additional_yaml/ozw.yaml

https://github.com/FutureTense/lock-manager/assets/lock_manager_additional_yaml/ozw.yaml

lock-manager/assets/lock_manager_additional_yaml/ozw.yaml

[ozw.yaml](https://github.com/FutureTense/lock-manager/blob/master/assets/lock_manager_additional_yaml/ozw.yaml)

-->



## OZW Package File:

[assets/lock_manager_additional_yaml/ozw.yaml](../../blob/master/assets/lock_manager_additional_yaml/ozw.yaml)

## ZWave Package File:

[assets/lock_manager_additional_yaml/zwave.yaml](../../blob/master/assets/lock_manager_additional_yaml/zwave.yaml)