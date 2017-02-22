**[Overview](#Overview)**  
- [Features](#Features)  
- [Installation](#Installation)  
- [Usage](#Usage)  
- [Demo](#Demo)  

**[BleShepherd Class](#BleShepherd)**  
- APIs  
  - [new BleShepherd()](#API_BShepherdCcbnp) with `cc-bnp` sub-module  
  - [new BleShepherd()](#API_BShepherdNoble) with `noble` sub-module  
  - [central.start()](#API_start)  
  - [central.stop()](#API_stop)  
  - [central.reset()](#API_reset)  
  - [central.tuneScan()](#API_tuneScan)  
  - [central.tuneLink()](#API_tuneLink)  
  - [central.permitJoin()](#API_permitJoin)  
  - [central.list()](#API_list)  
  - [central.find()](#API_find)  
  - [central.remove()](#API_remove)  
  - [central.declare()](#API_declare)  
  - [central.support()](#API_support)  
  - [Blocker](#Blocker)  
    - [blocker.enable()](#API_enable)  
    - [blocker.disable()](#API_disable)  
    - [blocker.isEnabled()](#API_isEnabled)  
    - [blocker.block()](#API_block)  
    - [blocker.unblock()](#API_unblock)  
- Events  
  - ['ready'](#EVT_ready)  
  - ['error'](#EVT_error)  
  - ['permitJoining'](#EVT_permit)  
  - ['ind'](#EVT_ind)  
    - 'devIncoming', 'devLeaving', 'devStatus', 'devNeedPasskey', 'attNotify' and 'attChange'  

**[BlePeripheral Class](#BlePeripheral)**  
- APIs
  - [peripheral.connect()](#API_connect)  
  - [peripheral.disconnect()](#API_disconnect)  
  - [peripheral.tuneLink()](#API_periTuneLink)  
  - [peripheral.secure()](#API_secure)  
  - [peripheral.returnPasskey()](#API_returnPasskey)  
  - [peripheral.maintain()](#API_maintain)  
  - [peripheral.read()](#API_read)  
  - [peripheral.readDesc()](#API_readDesc)  
  - [peripheral.write()](#API_write)  
  - [peripheral.configNotify()](#API_configNotify)  
  - [peripheral.onNotified()](#API_onNotified)  
  - [peripheral.dump()](#API_dump)  

**[Advanced topics](#Advanced)**  
**[Example](#Example)**  