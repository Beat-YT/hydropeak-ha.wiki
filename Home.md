# HydroPeak Integration Documentation


Hydro-Québec offers multiple savings programs based on peak events. More details are available on Hydro-Québec's website:
- [English: Offers to save this winter](https://www.hydroquebec.com/residential/energy-wise/offers-to-save-this-winter/index.html)
- [Français: Offres pour économiser cet hiver](https://www.hydroquebec.com/residentiel/mieux-consommer/offres-pour-economiser-cet-hiver/index.html)

This integration uses Hydro-Québec Open Data to provide peak event information and helps you prepare and optimize your energy usage during these times.



## Configuration

When adding the integration to Home Assistant, you will need to know your rate plan offer. For example:
- **Flex-D**: Your offer is `TPC-DPC`
- **Winter Credit**: Your offer is `CPC-D`

You can configure the integration directly within Home Assistant to align with your specific rate plan and needs.

For a list of rate plan offers, visit [Hydro-Québec Rate Plan Offers](https://donnees.hydroquebec.com/explore/dataset/evenements-pointe/information/)


## Sensors

HydroPeak provides the following sensors to monitor and prepare for peak events:

### **Next Event Begin**
- **Entity ID**: `sensor.hydropeak_*_event_start`
- **Description**: A timestamp indicating when the next peak event begins.

### **Next Event End**
- **Entity ID**: `sensor.hydropeak_*_event_end`
- **Description**: A timestamp indicating when the next peak event ends.

### **Next Preheat Start**
- **Entity ID**: `sensor.hydropeak_*_preheat`
- **Description**: A configurable timestamp allowing you to prepare devices in advance of a peak event.



## Notes

- Ensure you configure the integration with the correct rate plan offer for accurate results.
- Use the sensors in your automations to turn off non-essential devices, adjust heating, or prepare your smart home for peak events.


By using HydroPeak, you can effectively manage your energy usage during Hydro-Québec peak events, reducing costs and contributing to energy efficiency.