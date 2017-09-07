<a name="Overview"></a>
<br />
## Overview  

**ble-shepherd** is a BLE network controller running on node.js. It is an extension of BLE *central* device that aims to help you in building a BLE machine network with less effort.(Here is a quick [**DEMO**](https://github.com/bluetoother/ble-shepherd/wiki#2-ble-webapp-with-http-server-and-reactjs)!)  

![BLE Network](https://github.com/bluetoother/documents/blob/master/ble-shepherd/ble_network.png)
  
**ble-shepherd** has all the features you need in controlling your BLE network, monitoring and operating BLE *peripheral* devices. This controller has carried many network managing things for you, i.e., auto scanning for *peripheral* devices, storing(/reloading) connected devices records to(/from) the built-in database, configuring connection parameters, and notifying online/offline status of devices with auto reconnection.  

It is easy to set and receive notifications from remote *peripherals*. Furthermore, reading resources from and writing values to *periphrals* is also simple, here is an example:  

``` js
peripheral.read('0x1800', '0x2a00', function (err, value) {
    // value is remotely read from the peripheral device
});
peripheral.write('0x1800', '0x2a02', { flag: false }, function (err) {
    // value is remotely write to the peripheral device
});
```

With **ble-shepherd**, you can get rid of such networking things and focus on your application logics. It opens another way of implementing IoT applications with BLE devices. With node.js, you can build your own application console(or dashboard) and design your own RESTful APIs in seconds. It's easy to make your BLE devices happy on the cloud.  
  
**Note**:  
At this moment, **ble-shepherd** is built on top of [cc-bnp](https://github.com/bluetoother/cc-bnp) and [noble](https://github.com/hedywings/noble) libraries. They are targeting on TI [CC254X BLE Network Processor](http://processors.wiki.ti.com/index.php/CC254X_WITH_EXT_MCU#Network_Processor) and [BLE4.0 USB adapter](https://github.com/sandeepmistry/node-bluetooth-hci-socket#compatible-bluetooth-40-usb-adapters), respectively. This project may support TI [CC264X](http://processors.wiki.ti.com/index.php/CC2640_BLE_Network_Processor) in the near future (if I can get the development tools). Please let me know if you have any suggestions about the BLE SoC solutions.  

<br />

#### Acronyms and Abbreviations  
* **BleShepherd**: Class exposed by `require('ble-shepherd')`  
* **BlePeripheral**: Class to create a software endpoint of a remote Peripheral Device on the central  
* **central**: Instance of BleShepherd Class  
* **peripheral**: Instance of BlePeripheral Class  
* **sid**: identifier of an Service, it could be Service UUID or Service handle  
* **cid**: identifier of an Characteristic, it could be Characteristic UUID or Characteristic handle  

<a name="Features"></a>
<br />
********************************************
## Features  

- Building your machine network with BLE devices.  
- Controlling the network with no pain. Features of auto reconnection, permission of device joining, built-in database, and many more are off-the-shelf.  
- Creating BLE IoT apps is simple and quick.  
- Allowing you to define _Services_ and _Characteristics_ on **ble-shepherd** itself to make it a BLE gadget. **ble-shepherd** not just plays as a network controller.  
- Based-on node.js. It's easy to integrate BLE apps with other services or frameworks, e.g., http server, express, React.js, Angular.js.  
- Supports [BIPSO](https://bluetoother.github.io/bipso)-compatible devices. ([IPSO Technical Archive](http://www.ipso-alliance.org/ipso-community/resources/technical-archive/))  

<a name="Installation"></a>
<br />
********************************************
## Installation  

> $ npm install ble-shepherd --save  

* Hardware
    - [SmartRF05EB (with CC2540EM)](http://www.ti.com/tool/cc2540dk)  
    - [CC2540 USB Dongle](http://www.ti.com/tool/CC2540EMK-USB)  
    - [BLE4.0 USB adapter](https://github.com/sandeepmistry/node-bluetooth-hci-socket#compatible-bluetooth-40-usb-adapters)
    - [CC2640R2F LaunchPad](http://www.ti.com/tool/LAUNCHXL-CC2640R2)  
    - [CC2650 SensorTag](http://www.ti.com/tool/cc2650stk)  

<a name="Usage"></a>
<br />
********************************************
## Usage  

The following example shows how to create a new instance of the `BleShepherd` class and call method `start()` to bring the `central` up with different sub-module.  

You can tackle something prior to your central starting, e.g., registering custom GATT definitions, registering a plugin.  
  
* Using `cc-bnp` as a sub-module  
  
```javascript
var BleShepherd = require('ble-shepherd');
var path = '/dev/ttyUSB0',      // The system path of the serial port to connect to BNP
    options: {                  // Serial port configuration options.
        baudRate: 115200,
        rtscts: true,
        flowControl: true
    };

var central = new BleShepherd('cc-bnp', path, options);

// do something before app starting
// usually register GATT definition by calling declare() here
// or register a plugin by calling support()

central.start();
```

* Using `noble` as a sub-module  
  
```javascript
var BleShepherd = require('ble-shepherd');

var central = new BleShepherd('noble');

// do something before app starting

central.start();
```

<a name="Demo"></a>  
<br />  
********************************************  
## Demo  

Here I made two demos to demonstrate how ble-shepherd can be integrated into a webapp along with different techniques. The first webapp uses [ExpressJS](https://expressjs.com/) and [Bootstrap](http://getbootstrap.com/) while the other uses node.js [http](https://nodejs.org/dist/latest-v4.x/docs/api/http.html#http_class_http_server) server and [ReactJS](https://facebook.github.io/react/).  

### 1. BLE webapp with ExpressJS and Bootstrap

[Here is the document](https://github.com/bluetoother/ble-shepherd/wiki/Demo) that shows how I built this app.  

![ble-shepherd webapp](https://github.com/bluetoother/documents/blob/master/ble-shepherd/bShepherdWeb.png)  

### 2. BLE webapp with HTTP Server and [ReactJS](https://facebook.github.io/react/)

In order to demonstrate without any physical device, I also made an app with some [BIPSO-compatible](https://bluetoother.github.io/bipso) mocks to simulate devices activities. You can follow the instructions in this [quick-demo](https://github.com/bluetoother/quick-demo) and try it out.  

![ble-shepherd demo](https://github.com/bluetoother/documents/blob/master/quick-demo/quick%20demo(ok).gif)  

<a name="BleShepherd"></a>
<br />  
********************************************  
## BleShepherd Class  

Exposed by `require('ble-shepherd')`. According to the different sub-module, this class needs to be filled with different parameters when creating a new instance.  

* **central** is an instance created by `new BleShepherd(subModule)`, where `subModule` can be either a string of `'cc-bnp'` or `'noble'` to specify the sub-module.  
* Each Command API supports both err-back callback style and promise-style if it is in an asynchronous manner.  

<a name="API_BShepherdCcbnp"></a>  
<br />  
********************************************  
### new BleShepherd(subModule, path[, opts])  
Create an instance of the BleShepherd class with `cc-bnp` sub-module. The created instance is denoted as `central` in this document.  

**Arguments**  

1. `subModule` (*String*): Should be specified as `'cc-bnp'`.  
2. `path` (*String*): A string that refers to the serial port system path, e.g., `'/dev/ttyUSB0'`.    
3. `opts` (*Object*): An object to set up the [seiralport configuration options](https://www.npmjs.com/package/serialport#serialport-path-options-opencallback). The following example shows the `opts` with its default value.  

**Returns**  

- (*Object*): central  

**Example**  

```javascript  
var BleShepherd = require('ble-shepherd');
var path = '/dev/ttyUSB0',  // The system path of the serial port to connect to BNP
    opts: {                 // Serial port configuration options.
        baudRate: 115200,
        rtscts: true,
        flowControl: true
    };

var central = new BleShepherd('cc-bnp', path, opts);
```

<a name="API_BShepherdNoble"></a>  
<br />  
********************************************  
### new BleShepherd(subModule)   
Create a new instance of the BleShepherd class with `noble` sub-module. The created instance is denoted as `central` in this document.  

**Arguments**  

1. `subModule` (*String*): Should be specified as `'noble'`.  

**Returns**  

- (*Object*): central  

**Example**  

```javascript  
var BleShepherd = require('ble-shepherd');

var central = new BleShepherd('noble');
```

<a name="API_start"></a>  
<br />  
********************************************  
### .start([callback])  
Connect to the SoC and start to run the central. The central will fire a `'ready'` event when it is start to running.  

**Arguments**  

1. `callback` (*Function*): `function (err) { }`. Get called when central start to running. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  

// callback-style
central.start(function(err) {
    if (err)
        console.log(err);
    else
        // do something after central started
});

// promise-style
central.start().then(function () {
    // do something after central started
}).fail(function (err) {
    console.log(err);
}).done();
```  

<a name="API_stop"></a>  
<br />  
********************************************  
### .stop([callback])  
Disconnect to the SoC and stop to run the central.  

**Arguments**  

1. `callback` (*Function*): `function (err) { }`. Get called when central stop to running. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)

**Example**  

```javascript
central.stop(function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_reset"></a>  
<br />  
********************************************  
### .reset([callback])  
Reset the network.  

**Arguments**  

1. `callback` (*Function*): `function (err) { }`. Get called when reset completes. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript
central.reset(function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_tuneScan"></a>  
<br />  
********************************************  
### .tuneScan(setting[, callback])  
Set up scan parameters of the BLE central.   

**Arguments**  

1. `setting` (*Object*): The following table shows the `setting` properties.  

    | Property | Type   | Mandatory | Description                                                                      | Default value |
    |----------|--------|-----------|----------------------------------------------------------------------------------|---------------|
    | time     | Number | optional  | Time to peform scanning(ms). `time` is only valid when using `cc-bnp` sub-module | 0x07d0        |
    | interval | Number | optional  | Scan interval(0.625ms).                                                          | 0x0010        |
    | window   | Number | optional  | Scan window(0.625ms).                                                            | 0x0010        
2. `callback` (*Function*): `function (err) { }`. Get called when parameters are set. The callback should be given if you don't use promise-style.  


**Returns**  

- (*Promise*)  

**Example**  

```javascript  
// with `cc-bnp` sub-module
central.tuneScan({ time: 2000, interval: 16, window: 16 }, function (err) {
    if (err)
        console.log(err);
});

// with `noble` sub-module, time can not be set
central.tuneScan({ interval: 16, window: 16 }, function (err) {
    if (err)
        console.log(err);
});

// just setting interval property of scan parameters
central.tuneScan({ interval: 4000 }, function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_tuneLink"></a>  
<br />  
********************************************  
### .tuneLink(setting[, callback])  
Set up link parameters of the BLE central.   

**Arguments**  

1. `setting` (*Object*): The following table shows the `setting` properties.  

    | Property | Type   | Mandatory | Description                                                                    | Default value |
    |----------|--------|-----------|--------------------------------------------------------------------------------|---------------|
    | interval | Number | optional  | Connection interval(1.25ms). This affects the transmission rate of connection. | 0x0018        |
    | latency  | Number | optional  | Connection slave latency(in number of connection events)                       | 0x0000        |
    | timeout  | Number | optional  | Connection supervision timeout(10ms)                                           | 0x00c8        |

2. `callback` (*Function*): `function (err) { }`. Get called when parameters are set. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)

**Example**  

```javascript
central.tuneLink({ interval: 8192, latency: 0, timeout: 1000 }, function (err) {
    if (err)
        console.log(err);
});

// just setting interval property of link parameters
central.tuneLink({ interval: 4000 }, function (err) {
    if (err)
        console.log(err);
});
```

<a name="API_permitJoin"></a>  
<br />  
********************************************  
### .permitJoin(duration)  
Allow or disallow devices to join the network. The central will fire a `'permitJoining'` event when central is opened or closed for devices to join the network.  

**Arguments**  

1. `duration` (*Number*): Time in seconds for the central to allow devices to join in the network. Set it to 0 will immediately close the admission.  

**Returns**  

- (*Object*): central  

**Example**  

```javascript
// permit devices to join for 60 seconds 
central.permitJoin(60);
```  

<a name="API_list"></a>  
<br />  
********************************************  
### .list([addrs])  
List records of joined Peripheral Devices managed by central.  

**Arguments**  

1. `addrs` (*String* | *String[]*): A single peripheral address or an array of peripheral addresses to query for their records. All device records will be returned if `addrs` is not given.  

**Returns**  

- (*Array*): Information of Peripheral Devices. Each record in the array is an object with properties shown in the following table.  

    | Property    | Type   | Description                                                               |
    |-------------|--------|---------------------------------------------------------------------------|
    | addr        | String | Address of the peripheral device                                          |
    | addrType    | String | Address type of the peripheral device                                     |
    | status      | String | Device status can be `online`, `offline`, or `idle`                       |
    | connHandle  | Number | Connection handle. It will be `null` if device status is not `online`.    |
    | servList    | Array  | Service list. Each entry in `servList` is the `servInfo` object.          |
    
    - `servInfo` should be an object with the following properties

        | Property | Type   | Description                                                             |
        |----------|--------|-------------------------------------------------------------------------|
        | uuid     | String | Service UUID.                                                           |
        | handle   | Number | Service handle.                                                         |
        | charList | Array  | Characteristic list. Each entry in `charList` is the `charInfo` object. |

    - `charInfo` should be an object with the following properties

        | Property | Type   | Description                                                             |
        |----------|--------|-------------------------------------------------------------------------|
        | uuid     | String | Characteristic UUID.                                                    |
        | handle   | Number | Characteristic handle.                                                  |

**Example**  

```javascript
var devRecords = central.list()

/*
devRecords is an array with records to show each Peripheral's information
[
    {
        addr: '0x544a165e1f53',
        addrType: 'public',
        status: 'online',
        connHdl: 70,
        servList: [
            {
                uuid: '0x1800',
                handle: 1,
                charList: [
                    { uuid: '0x2a00', handle: 3 },
                    { uuid: '0x2a01', handle: 5 },
                    { uuid: '0x2a02', handle: 7 },
                    { uuid: '0x2a03', handle: 9 },
                    { uuid: '0x2a04', handle: 11 }
                ]
            },
            {
                uuid: '0x1801',
                handle: 12,
                charList: [
                    { uuid: '0x2a05', handle: 14 }
                ]
            },
            {
                uuid: '0x180a',
                handle: 16,
                charList: [
                    { uuid: '0x2a23', handle: 18 },
                    { uuid: '0x2a24', handle: 20 },
                    { uuid: '0x2a25', handle: 22 },
                    { uuid: '0x2a26', handle: 24 },
                    { uuid: '0x2a27', handle: 26 },
                    { uuid: '0x2a28', handle: 28 },
                    { uuid: '0x2a29', handle: 30 },
                    { uuid: '0x2a2a', handle: 32 },
                    { uuid: '0x2a50', handle: 34 }
                ]
            },
            { 
                uuid: '0xffa0',
                handle: 35,
                charList: [ 
                    { uuid: '0xffa1', handle: 37 },
                    { uuid: '0xffa2', handle: 40 },
                    { uuid: '0xffa3', handle: 43 },
                    { uuid: '0xffa4', handle: 47 },
                    { uuid: '0xffa5', handle: 51 } 
                ]
            }
        ]
    },
    ...
]
*/
```  

<a name="API_find"></a>  
<br />  
********************************************  
### .find(addrOrHdl)  
Find a peripheral maintained by the central.  

**Arguments**  

1. `addrOrHdl` (*String* | *Number*): The address or connection handle of a peripheral.  

**Returns**  

- (*Object*): peripheral, an instance of the BlePeripheral class. Returns `undefined` if not found.  

**Example**  

```javascript  
// find() by address - use a string as the argument
var peripheral = central.find('0x78c5e570796e');

// find() by connection handle - use a number as the argument
var peripheral = central.find(0);
```  

<a name="API_remove"></a>  
<br />  
********************************************  
### .remove(addrOrHdl[, callback])  
Disconnect from the remote BLE peripheral and remove its record from database. The central will fire an `'ind'` event with meaasge type `'devLeaving'` when procedure of removing accomplished.  

**Arguments**  

1. `addrOrHdl` (*String* | *Number*): The address or connection handle of a peripheral which to be removed.  
2. `callback` (*Function*): `function (err) { }`. Get called when remove completes. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
central.on('ind', function (msg) { 
    if (msg.type === 'devLeaving')
        console.log(msg);
});

// remove() by address - use a string as the argument
central.remove('0x78c5e570796e', function (err) {
    if (err)
        console.log(err);
});

// remove() by connection handle - use a number as the argument
central.remove(0, function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_declare"></a>  
<br />  
********************************************  
### .declare(type, regObjs)  
Allows you to declare private Services or Characteristic definitions. The definition tells **ble-shepherd** of how to parse and build the packet.  

**Arguments**  

1. `type` (*String*): Can be `'service'` or `'characteristic'` to specify which type of definition to register with.  
2. `regObjs` (*Array*): An array of the _Service information object_ or _Characteristic information object_ according to the given `type`.  

Note: Learn more in section **Advanced topics**: [How to define your own Services and Characteristics](https://github.com/bluetoother/ble-shepherd/blob/master/doc/advanced_topics.md#addDefinition).  

**Returns**  

- (*Object*): central  

**Example**  

```javascript
// declare service definition
central.declare('service', [
    { name: 'simpleKeys', uuid: '0xffe0' },
    { name: 'accelerometer', uuid: '0xffa0' }
]);

// declare characteristic definition
central.declare('characteristic', [
    { name: 'keyPressState', uuid: '0xffe1', params: [ 'enable' ], types: [ 'uint8' ] }, 
    { name: 'accelerometerX', uuid: '0xffa3', params: [ 'x' ], types: [ 'uint8' ] }, 
    { name: 'accelerometerY', uuid: '0xffa4', params: [ 'y' ], types: [ 'uint8' ] }, 
    { name: 'accelerometerZ', uuid: '0xffa5', params: [ 'z' ], types: [ 'uint8' ] }, 
]);
```

<a name="API_support"></a>  
<br />  
********************************************  
### .support(devName, plugin)  
Register a plugin provided by the third-party module. The plugin tells **ble-shepherd** of how to recognize a third-party BLE module/product.  

**Arguments**  

1. `devName` (*String*): The name you'd like to use for the peripherals recognized by this plugin.  
2. `plugin` (*Object*): An plugin object provided by the device manufacturer.  

Note: Learn more in section **Advanced topics**: [How to create a Plugin for your own device](https://github.com/bluetoother/ble-shepherd/wiki/Advanced-topics#addPlugin).   
 
**Returns**  

- (*Boolean*): `true` if registration succeeds, otherwise `false`.  
  
**Example**  
  
```javascript  
// Require the plugin 'bshep-plugin-sivann-relay' for relay modules manufactured by sivann  
var sivannRelayPlugin = require('bshep-plugin-sivann-relay'); 

central.support('sivann-relay', sivannRelayPlugin);

central.on('ready', app);
central.start();

function app () {
    central.on('ind', function (msg) {
        var dev = msg.periph;

        switch (msg.type) {
            case 'devIncoming':
                if (dev.name === 'sivann-relay') {
                    // Do what you'd like to do with your 'sivann-relay' here,  
                    // such as attaching your notification handler or doing something magic to it  
                }
                break;

            case 'devLeaving':
                // ...
                break;
            
            // ...
        }
    });
}
```  

<a name="API_onDiscovered"></a>  
<br />  
********************************************  
### .onDiscovered(hdlr)  
Register a handler to handle discovered peripheral and decide whether to allow them to join the network.  

**Arguments**  

1. `hdlr` (*Function*): `function (periphInfo, callback) {}`. Handler function. `periphInfo` is an object with properties shown in the following table, and `callback` is a function with signature `function (err, accepted) {}`, `accepted` is a boolean value to let central know whether or not to add the peripheral to the network.

  * `periphInfo` data  

  | Property      | Type   | Description                           |  
  |---------------|--------|---------------------------------------|  
  | addr          | String | Address of the peripheral device      |  
  | advertisement | Object | Advertisement data of the peripheral. |  

  * `advertisement` data  

  | Property         | Type   | Mandatory | Description                                   |  
  |------------------|--------|-----------|-----------------------------------------------|  
  | flags            | Number | Optional  | Discovery Mode                                |  
  | serviceUuids     | Object | Optional  | An array of service UUID                      |  
  | localName        | String | Optional  | Local name                                    |  
  | txPowerLevel     | Number | Optional  | TX Power Leve                                 |  
  | connInterval     | Object | Optional  | Min and Max values of the connection interval |  
  | serviceData      | Object | Optional  | Service Data                                  |  
  | manufacturerData | Buffer | Optional  | Manufacturer Specific Data                    | 

**Returns**  

- (*Object*): central.  
  
**Example**  
  
```javascript  
var discoveredHdlr = function (peripheralInfo) {
    if (peripheralInfo.addr === '0xd05fb820ceef')
        return false;

    return true
}

central.onDiscovered(discoveredHdlr);
```  

<a name="Blocker"></a>  
<br />  
********************************************  
## Blocker Class  

`central.blocker` returns an instance of this class, it can be used to block unauthorized devices from join the network according to the blacklist or the whitelist. The instance, which is denoted as `blocker` in this document.  

* Note  
    - when blocker enabled with blacklist, only blocked device can not join the network.  
    - when blocker enabled with whitelist, only unblocked device can join the network.  

<a name="API_enable"></a>   
<br />  
********************************************  
### blocker.enable([type])  
Enable the blocker.  

**Arguments**  

1. `type` (*String*) : Can be `'black'` or `'white'` to enable the blocker with the blacklist or the whitelist. The blacklist will be used if not given.  

**Returns**  

- (*object*): blocker  

**Example**  

```javascript  
// enable with the blacklist
blocker.enable();

// enable with the blacklist
blocker.enable('black');

// enable with the whitelist
blocker.enable('white');
```  

<a name="API_disable"></a>  
<br />  
********************************************  
### blocker.disable()  
Disable the blocker.  

**Arguments**  

1. (*None*)  

**Returns**  

- (*object*): blocker  

**Example**  

```javascript  
blocker.disable();
```  

<a name="API_isEnabled"></a> 
<br />  
********************************************   
### blocker.isEnabled()  
To see if the blocker is enabled.  

**Arguments**  

1. (*None*)  

**Returns**  

- (*Boolean*): `true` if blocker enabled, otherwise `false`.  

**Example**  

```javascript  
blocker.isEnabled();
```  

<a name="API_block"></a>  
<br />  
********************************************  
### blocker.block(addr[, callback])  
Block a device from the network. Once a device has been blocked, central will always reject its joining request. If a device is already in the network, central will first remove it from the network.  

**Arguments**  

1. `addr` (*String*): Address of the peripheral device.  
2. `callback` (*Function*): `function (err) {}`. Get called when device successfully block from the network. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
blocker.block('0xd05fb820a6bd');  
```  

<a name="API_unblock"></a>  
<br />  
********************************************  
### blocker.unblock(addr[, callback])  
Unblock a device from the network.  

**Arguments**  

1. `addr` (*String*): Address of the peripheral device.  
2. `callback` (*Function*): `function (err) {}`. Get called when device successfully unblock from the network. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
blocker.unblock('0xd05fb820a6bd');
```  

<a name = "EVT_ready"></a>
<br />  
********************************************  
### Event: 'ready'  

Listener: `function() { }`  
The central will fire a `ready` event when central is ready.  

<a name = "EVT_error"></a>
<br />  
********************************************  
### Event: 'error'  

Listener: `function(err) { }`  
The central will fire an `error` event when an error occurs.  

<a name = "EVT_permit"></a>
<br />  
********************************************  
### Event: 'permitJoining'  

Listener: `function(joinTimeLeft) { }`  
The central will fire a `permitJoining` event when the central is allowing for devices to join the network, where `joinTimeLeft` is number of seconds left to allow devices to join the network. The event will be triggered at each tick of countdown.  

<a name = "EVT_ind"></a>  
<br />  
********************************************  
### Event: 'ind'  

Listener: `function(msg) { }`  
The central will fire an `ind` event upon receiving an indication from a peripheral. The `msg` is an object with the properties given in the table:  

| Property | Type             | Description                                                                                                                                 |
|----------|------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| type     | String           | Indication type, can be `'devIncoming'`, `'devLeaving'`, `'devStatus'`, `'devNeedPasskey'`, `'attNotify'` and  `'attChange'`.               |
| periph   | Object \| String | peripheral instance, except that when type === 'devLeaving', peripheral will be a string of the address (since peripheral has been removed) |
| data     | Depends          | Data along with the indication, which depends on the type of indication                                                                     |


* **devIncoming**  

    A peripheral has joined the network and synchronized with the remote.  

    * `msg.type` (*String*): `'devIncoming'`  
    * `msg.periph` (*Object*): peripheral  
    * `msg.data` (*String*): `undefined`  

<br />  

* **devLeaving**  

    A peripheral has just left the network.  

    * `msg.type` (*String*): `'devLeaving'`  
    * `msg.periph` (*String*): The address of which peripheral is leaving   
    * `msg.data` (*String*): Peripheral address  

<br />  

* **devStatus**  

    A peripheral has going online, going offline, or going to idle.  

    * `msg.type` (*String*): `'devStatus'`  
    * `msg.periph` (*Object*): peripheral  
    * `msg.data` (*String*): `'online'`, `'offline'`, or `'idle'`  

*  Note:  
    Due to limitation of the number of connections, a peripheral needs to be idle in order to allow other peripheral to join the network. During idle, you can still operate the peripheral, but can not receive notification or indication from the idle peripheral.  

<br />  

* **devNeedPasskey**  

    A connection is requesting for a passkey in encryption process. This event is cc-bnp only.  

    * `msg.type` (*String*): `'devNeedPasskey'` 
    * `msg.periph` (*Object*): peripheral 
    * `msg.data` (*Object*): This object has fileds of `devAddr`, `connHandle`, `uiInput`, and `uiOutput`.  

        ```js  
       {
            devAddr: '0x78c5e570796e',
            connHandle: 0,
            uiInput: 1,     // Whether to ask user to input a passcode, 0 or 1 means no or yes
            uiOutput: 0     // Whether to display a passcode, 0 or 1 means no or yes
        }
        ```  

<br />

* **attNotify**  

    Characteristic value indication or notification.  

    * `msg.type` (*String*): `'attNotify'`  
    * `msg.periph` (*Object*): peripheral  
    * `msg.data` (*Object*): Content of the notification. This object has fileds of `sid`, `cid`, and `value`.  
        - `value` is a Characteristic value  

        ```js  
        {
            sid: {
                uuid: '0xffe0',
                handle: 31
            },
            cid: {
                uuid: '0xffe1',
                handle: 33
            },
            value: { 
                enable: 0 
            }
        }
        ```  

<br />  

* **attChange**  

    When there is any change of Characteristic value from notification/indication or read/write responses.  

    * `msg.type` (*String*): `'attChange'`  
    * `msg.periph` (*Object*): peripheral  
    * `msg.data` (*Object*): Content of the changes. This object has fileds of `sid`, `cid`, and `value`.  
        - `value` is a raw buffer if Characteristic value is a buffer.  
        - `value` is a an object contains only the properties changed in Characteristic value if Characteristic value is an object.  

        ```js  
        {
            sid: {
                uuid: '0xffe0',
                handle: 31
            },
            cid: {
                uuid: '0xffe1',
                handle: 33
            },
            value: { 
                enable: 1
            }
        }
        ```  

    * Note:  
        The diffrence between `'attChange'` and `'attNotify'` is that data along with `'attNotify'` is which a Characteristic like to notify even if there is no change of it. A periodical notification is a good example, a Characteristic has to report something even there is no change of that thing. If the central does notice there is really something changed, it will then fire `'attChange'` to report the change(s). It is suggested to use `'attChange'` indication to update your GUI views, and to use `'attNotify'` indication to log data.  

<a name="BlePeripheral"></a>  
<br />  
*************************************************  
## BlePeripheral Class  

 `central.find(addrOrHdl)` returns an instance of this class, otherwise returns `undefined` if not found. The instance, which is denoted as `peripheral` in this document, represents a remote peripheral in the server.  

* **peripheral** is a software endpoint, which represents a remote BLE device, in **ble-shepherd**. You can use `central.find()` to find a connected _peripheral_ device with its address or connection handle. Once you get the endpoint, you can invoke its read()/write() methods to operate the remote device.   
* Each Command API supports both err-back callback style and promise-style if it is in an asynchronous manner.  

<a name="API_connect"></a>  
<br />  
*************************************************  
### .connect([callback])  
Connect to a remote BLE peripheral. The central will fire an `'ind'` event with message type `'devStatus'` and message data 'online' when connection is established and will fire an `'ind'` event with message type `'devIncoming'` when peripheral synchronization accomplished.  

**Arguments**  
- `callback` (*Function*): `function (err) { }`. Get called when connection between central and remote peripheral is established and peripheral incoming the network. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript
central.on('ind', function (msg) {
    if (msg.type === 'devStatus' && msg.status === 'onlone')
        console.log(msg);
});

central.on('ind', function (msg) {
    if (msg.type === 'devIncoming')
        console.log(msg);
});

var peripheral = central.find('0x78c5e570796e');
if (peripheral) {
    peripheral.connect(function (err) {
        if (err)
            console.log(err);
    });
}
```

<a name="API_disconnect"></a>  
<br />  
*************************************************  
### .disconnect([callback])  
Disconnect from the remote BLE peripheral. The central will fire an `'ind'` event with message type `'devStatus'` and message data 'offline' when procedure of disconnecting accomplished.   

**Arguments**  
- `callback` (*Function*): `function (err) { }`. Get called when connection between central and remote peripheral is disconnected. The callback should be given if you don't use promise-style.  

**Returns**   

- (*Promise*)  

**Example**  

```javascript  
central.on('ind', function (msg) {
    if (msg.type === 'devStatus' && msg.data === 'offline')
        console.log(msg);
});

peripheral.disconnect(function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_periTuneLink"></a>  
<br />  
*************************************************  
### .tuneLink(setting[, callback])  
Update link parameters of the peripheral.  

**Arguments**  

1. `setting` (*Object*): The following table shows the `setting` properties.  

    | Property | Type   | Mandatory | Description                                                                    | Default value |
    |----------|--------|-----------|--------------------------------------------------------------------------------|---------------|
    | interval | Number | optional  | Connection interval(1.25ms). This affects the transmission rate of connection. | 0x0018        |
    | latency  | Number | optional  | Connection slave latency(in number of connection events)                       | 0x0000        |
    | timeout  | Number | optional  | Connection supervision timeout(10ms)                                           | 0x00c8        |

2. `callback` (*Function*): `function (err) { }`. Get called when parameters are set.  The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
peripheral.tuneLink({ interval: 8192, latency: 0, timeout: 1000 }, function (err) {
    if (err)
        console.log(err);
});

// just setting interval property of link parameters
peripheral.tuneLink({ interval: 4000 }, function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_secure"></a>  
<br />  
*************************************************  
### .secure([setting][, callback])  
Encrypt the connection between central and peripheral. The central will fire an `'ind'` event along with message type `'devNeedPasskey'` if it requires a passkey during encryption procedure for MITM protection.  

Note: This command is cc-bnp only.  

**Arguments**  

1. `setting` (*Object*): Peripheral security setting. The following table shows the details of each property.  
2. `callback` (*Function*): `function (err) { }`. Get called when encryption completes. The callback should be given if you don't use promise-style.  

| Property | Type     | Mandatory | Description     | Default value |
|----------|----------|-----------|-----------------|---------------|
| pairMode | Number   | Optional  | pairing mode    | 0x01          |
| ioCap    | Number   | Optional  | io capabilities | 0x04          |
| mitm     | Boolean  | Optional  | MITM protection | true          |
| bond     | Boolean  | Optional  | bonding enable  | true          |

Note: Please refer to document [TI BLE Vendor Specific HCI Guide.pdf (P77)](https://github.com/bluetoother/documents/blob/master/cc-bnp/TI_BLE_Vendor_Specific_HCI_Guide.pdf) for `pairMode` and `ioCap` descriptions.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
var setting = {
    pairMode: 0x01, // WaitForReq
    ioCap: 0x04,    // KeyboardDisplay
    mitm: true,
    bond: true
}

central.on('ind', function (msg) {
    if (msg.type === 'devNeedPasskey') {
        // find the peripheral and send passkey to it by calling passPasskey() here
        console.log(msg);
    }
});

peripheral.encrypt(setting, function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_returnPasskey"></a>  
<br />  
*************************************************  
### .returnPasskey(passkey[, callback])  
Return the passkey required by the encryption procedure.  

Note: This command is cc-bnp only.  

**Arguments**  

1. `passkey` (*String*): 6 character ASCII string of numbers (ex. '019655')  
2. `callback` (*Function*): `function (err) { }`. Get called when passkey successfully transmitted to the remote peripheral. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
peripheral.returnPasskey('123456', function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_maintain"></a>  
<br />  
*************************************************  
### .maintain([callback])  
Maintain the peripheral instance. This will refresh its record on central by reading all Characteristic values from the remote device.  

**Arguments**  

1. `callback`(*Function*): `function (err) { }`. Get called when maintained. The callback should be given if you don't use promise-style.  

**Returns**  

- (*none*)  

**Example**  

```javascript  
peripheral.maintain(function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_read"></a>  
<br />  
*************************************************  
### .read(sid, cid[, callback])  
Read the value of an allocated Characteristic from the remote device.  

**Arguments**  

1. `sid` (*String* | *Number*): Service UUID or Service handle.  An `sid` given in string will be taken as an UUID, or given in number will be taken as a handle.  
2. `cid` (*String* | *Number*): Characteristic UUID or Characteristic handle.  An `cid` given in string will be taken as an UUID, or given in number will be taken as a handle.  
3. `callback` (*Function*): `function (err, value) { }`. Get called along with the read value. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
// read() by UUID - use string as the argument
peripheral.read('0x1800', '0x2a00', function (err, value) {
    if (err)
        console.log(err);
    else
        console.log(value);
});

// read() by handle - use number as the argument
peripheral.read(1, 3, function (err, value) {
    if (err)
        console.log(err);
    else
        console.log(value);
});
```  

<a name="API_readDesc"></a>  
<br />  
*************************************************  
### .readDesc(sid, cid[, callback])  
Read the description from an allocated Characteristic on the remote device.  

**Arguments**  

1. `sid` (*String* | *Number*): Service UUID or Service handle.  An `sid` given in string will be taken as an UUID, or given in number will be taken as a handle.  
2. `cid` (*String* | *Number*): Characteristic UUID or Characteristic handle.  An `cid` given in string will be taken as an UUID, or given in number will be taken as a handle.  
3. `callback` (*Function*): `function (err, description) { }`. Get called along with a characteristic description when the reading completes. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
peripheral.readDesc('0xfff0', '0xfff1', function (err, description) {
    if (err)
        console.log(err);
    else
        console.log(description);
});
```  

<a name="API_write"></a>  
<br />  
*************************************************  
### .write(sid, cid, value[, callback])  
Write a value to the allocated Characteristic on the remote device.  

**Arguments**  

1. `sid` (*String* | *Number*): Service UUID or Service handle.  An `sid` given in string will be taken as an UUID, or given in number will be taken as a handle.  
2. `cid` (*String* | *Number*): Characteristic UUID or Characteristic handle.  An `cid` given in string will be taken as an UUID, or given in number will be taken as a handle. 
3. `value` (*Object* | *Buffer*): Characteristic value. If the Characteristic is not a public one or is not registered through `central.declare()`, the `value` must be given with a buffer.  
4. `callback` (*Function*): `function (err) { }`. Get called when written. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
// characteristic is public 
peripheral.write('0x1800', '0x2a02', { flag: true }, function (err) {
    if (err)
        console.log(err);
});

// characteristic is private and its definition is not registered  
peripheral.write('0xfff0', '0xfff3', new Buffer([ 1 ]), function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_configNotify"></a>  
<br />  
*************************************************  
### .configNotify(sid, cid, config[, callback])  
Enable or disable the indication/notification of a Characteristic.  

**Arguments**  

1. `sid` (*String* | *Number*): Service UUID or Service handle.  An `sid` given in string will be taken as an UUID, or given in number will be taken as a handle.  
2. `cid` (*String* | *Number*): Characteristic UUID or Characteristic handle.  An `cid` given in string will be taken as an UUID, or given in number will be taken as a handle.  
3. `config` (*Boolean*): `true` to enable and `false` to disable indication/notification of the characteristic.  
4. `callback` (*Function*): `function (err) { }`. Get called when the configuration is set. The callback should be given if you don't use promise-style.  

**Returns**  

- (*Promise*)  

**Example**  

```javascript  
peripheral.configNotify('0xfff0', '0xfff4', true, function (err) {
    if (err)
        console.log(err);
});
```  

<a name="API_onNotified"></a>  
<br />  
*************************************************  
### .onNotified(sid, cid, fn)  
Register a handler to handle notification or indication of the Characteristic.  

**Arguments**  

1. `sid` (*String* | *Number*): Service UUID or Service handle.  An `sid` given in string will be taken as an UUID, or given in number will be taken as a handle.  
2. `cid` (*String* | *Number*): Characteristic UUID or Characteristic handle.  An `cid` given in string will be taken as an UUID, or given in number will be taken as a handle.  
3. `fn` (*Function*): Handler function.  

**Returns**  

- (*Object*): peripheral  

**Example**  

```javascript  
    peripheral.onNotified('0xffe0', '0xffe1', processInd);

    function processInd (data) {
        console.log(data);
    }
```  

<a name="API_dump"></a>  
<br />  
*************************************************  
### .dump([sid[, cid]])  
Dump record of the peripheral if arguments not given, dump a specified Service if only given `sid` or dump a specified Characteristic if given `sid` and `cid`. 

**Arguments**  

1. `sid` (*String* | *Number*): Service UUID or Service handle.  An `sid` given in string will be taken as an UUID, otherwise it will be taken as a handle.  
2. `cid` (*String* | *Number*): Characteristic UUID or Characteristic handle.  An `cid` given in string will be taken as an UUID, otherwise it will be taken as a handle.  

**Returns**  

- (*object*): peripheral record, Service record or Characteristic record  

    - peripheral record  

    | Property | Type   | Description                                                          |
    |----------|--------|----------------------------------------------------------------------|
    | addr     | String | Address of the peripheral device                                     |
    | status   | String | Status of the peripheral device                                      |
    | addrType | String | Address type of the peripheral device                                |
    | servList | Array  | Service list. Each entry in `servList` is the Service record object  |

    - Service record  

    | Property    | Type   | Description                                                                       |
    |-------------|--------|-----------------------------------------------------------------------------------|
    | uuid        | String | Service UUID                                                                      |
    | handle      | Number | Service handle                                                                    |
    | startHandle | Number | Start handle of the Service                                                       |
    | endHandle   | Number | End handle of the Service                                                         |
    | charList    | Array  | Characteristic list. Each entry in `charList` is the Characteristic record object |

    - Characteristic record  

    | Property | Type             | Description                |
    |----------|------------------|----------------------------|
    | uuid     | String           | Characteristic UUID        |
    | handle   | Number           | Characteristic handle      |
    | prop     | Array            | Characteristic property    |
    | desc     | String           | Characteristic description |
    | value    | Object \| Buffer | Characteristic value       |

    - Characteristic property, `prop` may include: 'broadcast', 'read', 'writeWithoutResponse', 'write', 'notify', 'indicate', 'authenticatedSignedWrites', 'extendedProperties' 

**Example**  

```javascript  
// dump a peripheral record
peripheral.dump();

// dump a Service record
peripheral.dump('0x1800');

// dump a Characteristic record
peripheral.dump('0x1800', '0x2a00');
```  


<a name="Advanced"></a>  
<br />  
*************************************************  
## Advanced topics  

Here is a [tutorial of the advanced topics](https://github.com/bluetoother/ble-shepherd/wiki/Advanced-topics) to illustrate how to do further settings in ble-shepherd, e.g., register private definitions.  

- [How to define your own Services and Characteristics.](https://github.com/bluetoother/ble-shepherd/wiki/Advanced-topics#addDefinition)  
- [How to add your own Services to central.](https://github.com/bluetoother/ble-shepherd/wiki/Advanced-topics#addService)  
- [How to create a Plugin belong your own device.](https://github.com/bluetoother/ble-shepherd/wiki/Advanced-topics#addPlugin)  

<a name="Example"></a>  
<br />  
********************************************  
## Example  

[sensorTagApp.js](https://github.com/bluetoother/ble-shepherd/blob/master/examples/sensorTagApp.js) is a very simple application with a sensorTag and a keyFob.  