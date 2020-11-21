# Additional Setup

## [For Easy Mode click here](https://github.com/FutureTense/lock-manager/wiki/Additional-Steps#easy-mode)

Before your lock will respond to automations, you will need to create `input_boolean.allow_automation_execution` and `binary_sensor.allow_automation`. These are used _extensivly_ throught the project.  When Home Assistant starts up, several of lock-manager’s automations will be called, which if you have notifications on will send unnecessary notifications. The allow_automations boolean will prevent those automations from firing.  When Home Assistant is finished loading, the allow_automations should be turned on, allowing lock-manager automations to execute.


# Easy Mode

Create a new file in your `packages` directory called `lock_manager_additional.yaml` and add one of the following:

## OZW Package File:
```yaml
input_boolean:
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

automation:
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
```yaml
input_boolean:
    allow_automation_execution:
        name: 'Allow Automation'
        initial: off

    system_ready:
        name: 'System Ready'
        initial: off

binary_sensor:
    - platform: template
      sensors:
        allow_automation:
          friendly_name: "Allow Automation"
          value_template: "{{ is_state('input_boolean.allow_automation_execution', 'on') }}"    

automation:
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
        - platform: event
          event_type: zwave.network_complete
        - platform: event
          event_type: zwave.network_ready
        - platform: event
          event_type: zwave.network_complete_some_dead
      action:
        - service: homeassistant.turn_on
          entity_id: input_boolean.allow_automation_execution
```