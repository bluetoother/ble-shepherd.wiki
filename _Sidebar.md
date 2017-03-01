**[Overview](#Overview)**  
- [Features](#Features)  
- [Installation](#Installation)  
- [Usage](#Usage)  
- [Demo](#Demo)  

**[BleShepherd Class](#BleShepherd)**  
- APIs  
  - [new BleShepherd()](#API_BShepherdCcbnp) with `cc-bnp` sub-module  
  - [new BleShepherd()](#API_BShepherdNoble) with `noble` sub-module  
  - [start()](#API_start)  
  - [stop()](#API_stop)  
  - [reset()](#API_reset)  
  - [tuneScan()](#API_tuneScan)  
  - [tuneLink()](#API_tuneLink)  
  - [permitJoin()](#API_permitJoin)  
  - [list()](#API_list)  
  - [find()](#API_find)  
  - [remove()](#API_remove)  
  - [declare()](#API_declare)  
  - [support()](#API_support)  
  - [onDiscovered()](#API_onDiscovered)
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
  - [connect()](#API_connect)  
  - [disconnect()](#API_disconnect)  
  - [tuneLink()](#API_periTuneLink)  
  - [secure()](#API_secure)  
  - [returnPasskey()](#API_returnPasskey)  
  - [maintain()](#API_maintain)  
  - [read()](#API_read)  
  - [readDesc()](#API_readDesc)  
  - [write()](#API_write)  
  - [configNotify()](#API_configNotify)  
  - [onNotified()](#API_onNotified)  
  - [dump()](#API_dump)  

**[Advanced topics](#Advanced)**  
**[Example](#Example)**  