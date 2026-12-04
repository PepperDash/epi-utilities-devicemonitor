![PepperDash Essentials Plugin](./images/essentials-plugin-blue.png)

# PepperDash Utilities Device Monitor

> Device Monitor Class - For use with or without Dynfusion

``` json

{
    "key" : "devMon",
    "name" : "Device Monitor",
    "group" : "api",
    "type" : "devicemonitor",
    "properties" : 
    {
        "Devices" : 
        {
            "SimplWindowsDevice1": // Key can be any string
            {
                "name" : "Test 1", // Name that will be used in log and on the bridge 
                "warningTimeout" : 60, // Timeout until warning, Required for Simpl devices only
                "errorTimeout" : 180, // Timeout until error, Required for simple devices only 
                "logToProcessor": true, // Log warnings and errors to processor, not yet implemented 
                "logToDevices": true, // Include this device in the room health message ("Room OK" / "Error! <names> offline.")
                "joinNumber": 1 // Bridge join number 
            },

            "EssentialsDevice1":
            {
                "name": "Display01",
                "deviceKey" : "panasonicDisplay01", // Essentials based devices require a key for the device. Devices without keys will be created as Simpl devices. 
                "logToProcessor": true,
                "logToDevices": true,
                "joinNumber": 3
            }
        }
    }
},
```

> [!NOTE]
> **Essentials v3:** `LogToDeviceKeys` is no longer supported and is ignored. Essentials v3 removed the
> `ILogStringsWithLevel` interface, so the room health message can't be written into other devices' logs
> (for example DynFusion). If a config still has `LogToDeviceKeys`, the plugin logs one warning at startup.
> The room health message is still written to this device's log and sent on the bridge. `logToDevices` still
> chooses which devices count toward it.

``` json
{
    "key": "devmon-bridge",
    "type": "eiscApiAdvanced",
    "group": "api",
    "properties": {
        "control": { "ipid": "d0", "method": "ipidTcp", "tcpSshProperties": { "address": "127.0.0.2", "port": 0 } },
        "devices": [ { "deviceKey": "devMon", "joinStart": 1 } ]
    }
}

'''
