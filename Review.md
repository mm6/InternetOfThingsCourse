# Carnegie Mellon University

# 95-733 Internet of Things

### Review Notes for Final Exam

### Primary article: Enabling the Internet of Things

+ localized scalability
+ physical web
+ URI vs. URL vs. URN
+ gateway devices
+ proxy service
+ smartphone interaction - direct and proxy
+ closed systems and private APIs
+ NFC, QR Codes, and BLE
+ Schema.org
+ AJAX
+ Alternative approaches to IoT
    + peer-to-peer with gateway
    + centralized IoT service
+ Infrared beacons and URLs from Cooltown
+ Requirements for connecting directly to the internet and how that impacts cost and power consumption
+ low performance communication standards: ZigBee, 6LoWPAN, Bluetooth LE
+ proximity sharing
+ discovery and trust
+ edge computing and cloudlets
+ the problem with specialized native smart phone apps
+ discovery
+ ubiquitous information gathering, context sensing, and control
+ privacy and security
+ associating a Web URI with every person, place and thing
+ BLE Beacons and URIs

### Four styles of web interaction using HTTP lecture notes

+ Traditional request response
+ AJAX interactions
+ WebSockets

### Two additional HTTP approaches

+ Server-Sent Events (SSE)
+ Webhooks

### Web sockets lecture notes

+ Web sockets in Javascript
+ Websockets are supported in a variety of languages (e.g. JEE)
+ Node-red has a web socket node

### The publish subscribe pattern and MQTT lecture notes

+ Decoupling
+ MQTT
+ MQTT client types (publisher and subscriber)
+ MQTT and web sockets
+ Durable and non-durable subscriptions
+ MQTT last will and testament
+ MQTT qualities of service
+ MQTT hierarchical namespace

### Seminal article: The Computer for the 21st Century, 1991

+ Computers disappear into the background
+ Tabs, pads, and boards
+ Ubiquitous computing
+ The active badge
+ Scrap computers


### Primary article: People, Places, Things: Web Presence for the Real World

+ HP Cooltown
+ Web presence for people, places and things
+ URLs for addressing
+ URL Beaconing and URL sensing for discovery
+ Building on the web
    + low barrier to entry
    + device, language, and service independent protocol
    + content evolution and not interface heterogeneity
    + Ubiquity
    + eSquirt
    + ID resolution
+ Place managers

### Primary article: Sensor Andrew at Carnegie Mellon

+ Using a traditional IM framework for IoT
+ Traditional IM applications
+ SMTP architecture
+ XMPP architecture
+ Publish/Subscribe messaging
+ XML document transfer for messaging in XMPP

### Primary article: OpenChirp at Carnegie Mellon

+ OpenChirp
+ LoRaWAN
+ LPWAN
+ LoRaBug

### Microcontrollers and PAN Protocols lecture notes

+ Smart connected products changing established industries
+ What is a micro controller?
+ What is a PAN?
+ Capabilities of smart connected products:
     Monitoring, Control, Optimization, Autonomy
+ EnOcean, ZigBee, Thread, Bluetooth, Wi-Fi, 802.15.4 and 6LoWPAN

### Bluetooth lecture notes

+ Bluetooth and Bluetooth Low Energy
+ Discovery, clients and servers
+ GAP
+ GATT
+ Profiles, Services, and Characteristics
+ Review BLE code presented in class

### Web of Things Architecture at W3C

+ [Jeff Jaffe (W3C) at Industry of Things World video](https://www.youtube.com/watch?v=VKKxnk-aRhY&feature=youtu.be&list=PLEyJjfPQS2aCnJ7fktjgmnwvl_RmsvQbd)
+ Servient
+ Properties, Events, Actions
+ Thing Description (TD)
+ WoT Scripting API

### Self-sovereign Identity and Blockchains lecture notes (Not covered in F26)

+ SSI Offline
+ SSI Online
+ Existing systems and standards
+ blockchains

### Smart cities lecture notes (See slides from Week 7 on Smart Cities)

+ Transportation
+ Human Services
+ Safety
+ Conservation
+ BART API
+ Example from IBM on water conservation

### Google Charts

+ Google Charts basics
+ Google charts in course Project 2

### Photon 2 microcontroller lecture notes

+ What is firmware?
+ How did our Photon 2 communicate with our node.js server?
+ Be able to read and interpret a simple firmware application.
+ The Particle Device Cloud and OTA updates

### Industrial Internet of Things (IIOT) lecture notes

+ SCADA
+ PLC

### CoAP and REST lecture notes

+ Direct Integration Pattern
+ Gateway Integration Pattern
+ Cloud Integration Pattern
+ REST design principles
+ Constrained Application Protocol (CoAP)
+ Compare CoAP with HTTP interaction
+ How does CoAP provide reliability over UDP?
+ CoAP Request/Acknowledge/Callback
+ CoAP publish subscribe
+ CoAP resource discovery

### Flow Programming and Edge Analytics

+ Node-Red
+ Flow based programming
+ Nodes
+ Messages (msg.payload)
+ HTTP Nodes, MQTT Nodes, Websocket Nodes, SSE Nodes
+ Integration role at the edge

### Review Project 1

+ Heartbeat firmware for the microcontroller
+ Node-RED flows and JavaScript
+ Build a web site using Node.js
+ Design a node-red flow that makes HTTP requests to Node.js
+ AJAX and Node.js
+ Websocket programming using Node.js and Node-RED


### Review Project 2

+ MouseTracker Publish/Subscribe using MQTT
+ Monitoring light levels with a microcontroller
+ Making HTTP requests from a microcontroller
+ Publishing light levels with Node-RED to MQTT
+ Multiple subscribers to MQTT
+ Visualization with Google Charts


### Review Project 3 (In Fall 2026, this was demonstrated in class)

+ BLE and the LightBlue phone application
+ BLE to a Node-RED BLE node
+ Node-red to MQTT
+ Browser subscribes to MQTT over websockets
+ Visualization of light values on a browser with Google charts
