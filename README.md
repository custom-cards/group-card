# Group card

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=custom-cards&repository=group-card&category=plugin)

Is a simple card that expands a group to a list of entities to be used with `entities`, `glance`, etc. 

<!-- ha-marketplace:exclude-start -->

## Installation

Use [HACS](https://hacs.xyz) or follow this [guide](https://github.com/thomasloven/hass-config/wiki/Lovelace-Plugins)

```yaml
resources:
  url: /local/group-card.js
  type: module
```

<!-- ha-marketplace:exclude-end -->

## Options

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| type | string | **Required** | `custom:group-card`
| card | object | **Required** | Card object 
| group | string | **Required** | The entity_id of a group
| row | object | Optional | The additional parameters to be added to each entity object to customize each row.
| entities_vars | object | optional | The entity variables depends of card type use and need to have same device_class

Card object

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| type | string | **Required** | A type of card (ex.`glance`) from lovelace
| title | object | optional | Title of the card
| ... | other | optional | Other parameters supported by card type above

Entities vars

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| type | string | **Required** | A type of card (ex.`glance`) from lovelace
| ... | other | optional | Other parameters supported by type above for each entity card 

## Examples

Show all with some exceptions:
```yaml
- type: custom:group-card
  card:
    type: entities
    title: Group card
  group: group.bedroom
```

```yaml
- type: custom:group-card
  card:
    type: vertical-stack
    title: My lights
  group: group.lights
  entities_vars:
    type: light

```yaml
- type: custom:group-card
  card:
    type: entities
    title: Group card
  group: group.bedroom
  row:
    type: custom:light-entity-row
    showColorPicker: true
    type: vertical-stack
    title: Temparatures
  group: group.my_sensors
  entities_vars:
    type: sensor
    graph: line
```

## Credits
- [ciotlosm](https://github.com/ciotlosm)
