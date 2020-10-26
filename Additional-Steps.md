# Additional Setup

## [For Easy Mode click here](https://github.com/FutureTense/lock-manager/wiki/Additional-Steps#easy-mode)

Before your lock will respond to automations, you will need to add a couple of things to your existing configuration. The first is you need to add the following `input_booleans`:

```
allow_automation_execution:
  name: 'Allow Automation'
  initial: off

system_ready:
  name: 'System Ready'
  initial: off

```

and you will also need to create these `binary_sensor`

```
binary_sensor:
 - platform: template
   sensors:
    allow_automation:
      friendly_name: "Allow Automation"
      value_template: "{{ is_state('input_boolean.allow_automation_execution', 'on') }}"
```

`binary_sensor.allow_automation` is used _extensivly_ throught the project. If you examine the code, you see it will refered to the `input_boolean.allow_automation_execution`. The reasons for a seperate input_boolean and binary_sensor are beyond the scope of this document.

When Home Assistant starts up, several of this project's automations will be called, which if you have notifications on will send unnecessary notifications. The allow_automations boolean will prevent those automations from firing. However, in order for this to work you still need to add a few more things.

Add the following to you Home Assistant Automations (not in this project!)

## OpenZWave Beta Users
```
- alias: open_zwave_network_down
  initial_state: true
  trigger:
    - platform: state
      entity_id: binary_sensor.ozw_network_status
      to: "off"
  action:
    - service: homeassistant.turn_off
      entity_id: input_boolean.allow_automation_execution

- alias: open_zwave_network_up
  initial_state: true
  trigger:
    - platform: homeassistant
      event: start
    - platform: state
      entity_id: binary_sensor.ozw_network_status
      to: "on"
  condition:
    - condition: state
      entity_id: binary_sensor.ozw_network_status
      state: "on"
  action:
    - service: homeassistant.turn_on
      entity_id: input_boolean.allow_automation_execution
```
Additionally you'll need an extra `binary_sensor`:
```
binary_sensor:
  - platform: mqtt
    name: ozw_network_status
    state_topic: OpenZWave/1/status/
    value_template: >
      {{ "ON" if value_json.Status in ["driverAwakeNodesQueried", "driverAllNodesQueriedSomeDead", "driverAllNodesQueried"] else "OFF" }}
    json_attributes_topic: OpenZWave/1/status/
    device_class: "connectivity"
```

## Old ZWave Users:
```
- alias: open_zwave_network_down
  initial_state: true
  trigger:
    platform: event
    event_type: zwave.network_stop
  action:
    - service: homeassistant.turn_off
      entity_id: input_boolean.allow_automation_execution

- alias: open_zwave_network_up
  initial_state: true
  trigger:
    platform: event
    event_type: zwave.network_start
  action:
    - service: homeassistant.turn_on
      entity_id: input_boolean.allow_automation_execution
```


This ensures that your input_boolean.allow_automation_exectuion is turned off at startup. After your Zwave devices have been loaded, script.system_cleanup is called, which will enable this boolean and allow your automations to execute. As it takes some time for your Zwave devices to actually load, use binary_sensor.system_ready sensor on the GUI so the end user knows when everything is ready to go.

# Easy Mode

Create a new file in your `packages` directory called `lock-manager-additional.yaml` and add one of the following:

## OZW Package File:
```
input_booleans:
    allow_automation_execution:
        name: 'Allow Automation'
        initial: off

    system_ready:
        name: 'System Ready'
        initial: off

binary_sensor:
    - platform: mqtt
      name: ozw_network_status
      state_topic: OpenZWave/1/status/
      value_template: >
          {{ "ON" if value_json.Status in ["driverAwakeNodesQueried", "driverAllNodesQueriedSomeDead", "driverAllNodesQueried"] else "OFF" }}
      json_attributes_topic: OpenZWave/1/status/
      device_class: "connectivity"

    - platform: template
      sensors:
        allow_automation:
        friendly_name: "Allow Automation"
        value_template: "{{ is_state('input_boolean.allow_automation_execution', 'on') }}"

automations:
    - alias: open_zwave_network_down
      initial_state: true
      trigger:
        - platform: state
          entity_id: binary_sensor.ozw_network_status
          to: "off"
      action:
        - service: homeassistant.turn_off
          entity_id: input_boolean.allow_automation_execution

    - alias: open_zwave_network_up
      initial_state: true
      trigger:
        - platform: homeassistant
          event: start
        - platform: state
          entity_id: binary_sensor.ozw_network_status
          to: "on"
      condition:
        - condition: state
          entity_id: binary_sensor.ozw_network_status
          state: "on"
      action:
        - service: homeassistant.turn_on
          entity_id: input_boolean.allow_automation_execution
```

## ZWave Package File:
```
input_booleans:
    allow_automation_execution:
        name: 'Allow Automation'
        initial: off

    system_ready:
        name: 'System Ready'
        initial: off

binary_sensor:
    - platform: mqtt
      name: ozw_network_status
      state_topic: OpenZWave/1/status/
      value_template: >
          {{ "ON" if value_json.Status in ["driverAwakeNodesQueried", "driverAllNodesQueriedSomeDead", "driverAllNodesQueried"] else "OFF" }}
      json_attributes_topic: OpenZWave/1/status/
      device_class: "connectivity"

    - platform: template
      sensors:
        allow_automation:
        friendly_name: "Allow Automation"
        value_template: "{{ is_state('input_boolean.allow_automation_execution', 'on') }}"

automations:
    - alias: open_zwave_network_down
      initial_state: true
      trigger:
        platform: event
        event_type: zwave.network_stop
      action:
        - service: homeassistant.turn_off
          entity_id: input_boolean.allow_automation_execution

    - alias: open_zwave_network_up
      initial_state: true
      trigger:
        - platform: homeassistant
          event: start
        - platform: event
          event_type: zwave.network_start
      condition:
        - condition: state
          entity_id: binary_sensor.ozw_network_status
          state: "on"
      action:
        - service: homeassistant.turn_on
          entity_id: input_boolean.allow_automation_execution
```