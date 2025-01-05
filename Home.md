# Configuration

When adding the Hydro-Peak integration to Home Assistant, you will need to know your rate plan offer. For example:
- **Flex-D**: Your offer is `TPC-DPC`
- **Winter Credit**: Your offer is `CPC-D`

You can configure the integration directly within Home Assistant to align with your specific rate plan and needs.

For a list of rate plan offers, visit [Hydro-Québec Rate Plan Offers](https://donnees.hydroquebec.com/explore/dataset/evenements-pointe/information/)




 
# Automations

Automations are a core feature of Home Assistant, allowing you to create rules and behaviors for your smart home devices. A blueprint is a template that simplifies the process of creating automations by providing pre-configured settings and triggers. Using blueprints, you can quickly set up automations tailored to HydroPeak.

### Winter Credit

Use the blueprint for Winter Credit to automate actions during peak events:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBeat-YT%2Fhydropeak-ha%2Frefs%2Fheads%2Fmain%2Fblueprints%2Fcpc-d.yaml)

### Flex-D

Use the blueprint for Flex-D to automate actions during peak events:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBeat-YT%2Fhydropeak-ha%2Frefs%2Fheads%2Fmain%2Fblueprints%2Fflex-d.yaml)




# Sensors

HydroPeak provides the following sensors to monitor and prepare for peak events (where * is your offer):

### **Next Event Begin**
- **Entity ID**: `sensor.hydropeak_*_event_start`
- **Description**: A timestamp indicating when the next peak event begins.

### **Next Event End**
- **Entity ID**: `sensor.hydropeak_*_event_end`
- **Description**: A timestamp indicating when the next peak event ends.

### **Next Preheat Start**
- **Entity ID**: `sensor.hydropeak_*_preheat`
- **Description**: A configurable timestamp allowing you to prepare devices in advance of a peak event.



# Notes

- Ensure you configure the integration with the correct rate plan offer for accurate results.
- Use the sensors in your automations to turn off non-essential devices, adjust heating, or prepare your smart home for peak events.