# Purpose
There are millions of traffic signs across the United States, each one intended to maintain the safety of drivers on the road. However, each year there are thousands of stop sign violations across Connecticut. In Bridgeport, CT, alone, there were almost 1500 stop sign violations in 2019. These include rolling stops, stopping after the white line, and at worst, complete ignorance of the stop sign without slowing down at all; all of these violations leave room for serious injury or death.

There exist solutions on the market that try to prevent this, such as:
* Radar speed limit signs
* Stop light cameras

However, these solutions are quite expensive, and in the case of the radar speed limit signs, it does not implement any consequences for drivers who speed and must replace any existing signs. In the case of stop light cameras, it can only be applied at stop lights, which are generally placed at much busier areas.

SensorStop aims to address this problem as a low-cost system that can be easily attached to existing signs and can detect both speeding and unlawful stops at stop signs, the data from which law enforcement can use as needed.

# Technical Approach
The basic design of our system is as follows: input will be received by the live camera feed on the unit, waiting for a car to approach. When it happens, the car’s license plate will be tracked and the plate number will be read. The code implementation will determine if the car has made a complete stop and if the car exceeded the speed limit. This data can then stored on and displayed on the web application, where the captures can be viewed and features such as analytics and data visualization can be implemented for analysis.

Our solution consists of the following hardware and software components that have been chosen to provide the best results given our constraints and end goals:

## Hardware Design
- Raspberry Pi 4 Model B with 8 GB RAM for processing
- Arducam HQ Camera Module and Arducam Camera Module V3 for image capture
- SanDisk 128GB Ultra microSDXC for data storage
- MakerFocus 3.7V LiPo Battery for power supply
- T-Rex Waterproof Mounting Tape for secure attachment to the stop sign
- Raspberry Pi PowerBoost Charger Power Supply for recharging
- Adafruit Ultimate GPS Breakout Module for geotagging images
- IPS LCD Touch Screen Display for monitoring
- Various connectors and cables for interfacing with components

In terms of work breakdown, the hardware-related tasks would best leverage the technical knowledge of the computer engineering group member. This member will be primarily concerned with optimally configuring these components to function per the expectations outlined in this report. This member will consult with advisors and/or fellow team members to assist with any complications. 


## Software Design
Below is the outline for the software design of our system:

### General Design
- Raspberry Pi OS as the operating system
- Python for software development
- Relevant libraries for image processing and analysis
- Custom scripts for image capture and transmission
- ~~GPS software/library for geotagging images~~ (not implemented)
- A web-based analytics dashboard for ~~data visualization and analysis~~ (not implemented)

### Web-based Analytics Dashboard
- Based on JavaScript and React
- Popular web development framework
- Chosen due to its built-in data visualization capabilities (dataviz)

### Object Detection and OCR
- YOLOv8 nano chosen due to its lightweight nature and lenient hardware requirements to perform optimally
- EasyOCR to analyze the captured images and turn the license plates into plain text which can be easily sent in a JSON file to the web dashboard to be displayed along with the image
