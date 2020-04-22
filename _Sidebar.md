# Topics
* [Main](https://github.com/Mattjet27/mdtesting/wiki)
* [Topic 1](https://github.com/Mattjet27/mdtesting/wiki/Topic-1)
* [Topic 2](https://github.com/Mattjet27/mdtesting/wiki/Topic-2)

- **Overview & concept of wrappers**
    - Working within TSM constraints
    - Optimization
    - Difference between driver implementations
    - TSM Pin Map Helper functions
    - Main Supported Drivers 
        - DCPower, Digital, Relay
    - Secondary Support Drivers
        - All functions not yet fully built out yet, but basic bare bones wrapper implementation provided using aforementioned wrapper concept
        - DAQmx, FGEN, SCOPE, FPGA, etc.
    - Note on lack of RF/RFPM support
- **Getting Started**
    - Where in project this code should exist
    - Where to find examples
- **Programming Guide**
    - DAQmx
    - DCPower
    - Digital
    - FGEN
    - FPGA
    - RELAY
    - SCOPE
- **VI Reference**
    - DAQmx
    - DCPower
        - Group VI refence by subfolder like Driver Help Docs - Source, Measure, Controller, Triggering & Events, etc.
    - Digital
        - Group VI refence by subfolder like Driver Help Docs - Configuration, Action, etc. 
    - FGEN
    - FPGA
    - RELAY
    - SCOPE
- **Best Practices**
    - Calling Pins to Sessions only once per code module when possible
    - Calling Get Site Numbers only once per code module when possible, and feeding that into the Pins to Sessions call(s), since they will call this function internally if not passed.