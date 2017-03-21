
**Main Plugin**

*    ~~Req-08 Import and export. Build devices from importing a CSV, and export the devices in a csv~~
*    Add licence algorithm / hash/whatever to generate valid licence and check if a licence is valid
*    OR contact homeseer to have them do the licence and such through their store (Think I remember a link)
*    Add a global scratchpad interface, able to take raw or scratchpad values from any associated devices and do math on them
*    Speak to Kevin about what is required to allow the app to access these data values and scratchpad values (Possibly making 2 new devices per existing device (raw and scratchpad) whose values are these raw or processed data. May also involve making a device to hold the accumulator thing
*    Test and confirm plugin works on Linux even with whatever extra libraries we're adding
*    Build plugin main parts of the plugin (Change lots from the example plugin code)
*    ~~Add support for multiple instances (licence, instance specific settings, instance specific device list)~~
*    ~~Store list of plugin associated devices with plugin~~
*    Add SIID graphics
*    ~~Answer question: Do we want to be able to have multiple instances of the plugin with same API selected? should they be able to see all the devices of that API or should devices be linked to the instance (so modbus plugin 1 sees only devices made by that plugin and not devices made by modbus plugin 2)?~~**Made it so devices are instance specific though can export from one instance to another**

*   Scratchpad convention: $(DeviceID) so $(155) for device 155 is the RawValue of device 155 (raw value is stored in the SIIDKey query string of the Plugin Extra data under the key "RawValue"
*    And #(DeviceID) is Processed value, able to chain together scratchpads

**Bacnet**


**Modbus**
*    ~~Add sanity check to poll interval (deleting the number, imediately updates the gatway with 0 time, and tries to poll it infinite times per second. So do let that happen, maybe minimum polling interval of 10 seconds, wait 30 before first poll or something)~~
*    Integrate with Poll device for status
*   ~~Discovering modbus devices should make the device point to this plugin (OR maybe not, and just discover devices that point to the correct plugin (THIS ONE))~~
*    modbus log and log to value don't do anything yet
*    Modbus gateway write single or write multiple register radio button not doing anything, not sure what it's supposed to do anyway.
*    **UI and controlls**
*   ~~Add all modbus register datatypes (Design doc says should support ALL types, these are:~~
*    ~~add buttons next to scratchpad and string format opening help boxes explaining how they work (placeholder until I figure out how they work)~~
*    ~~Scratchpad should have a device level, a gateway level (access all screatchpad results and raw results from slave devices) and a global level (access all scratchpad and raw datas total)~~
*    ~~Update images on main SIID page modbus device tab. (status thumbnails)~~ These are user defined thumbnails and they update when the user uploads them
*    ~~Device control should show up in the main device page. Isn't now for some reason. could be because of MISC info or other settings on the advanced page.~~
*    ~~**In Progress** Complete graphics and status tab like in Modbus plugin~~
*    ~~Clean up UI, make sure all the UI elements update appropriately when changed~~
*    Replace number input with a time-input. Poll interval not user friendly in current form (type in number of milliseconds). Either make my own time-input or use one of the less difficult Jquery ones
*    ~~Figure out how to override device deletion to update the gateway list of associated devices on device deletion, or **have the gateway's list update when anything discovers one of those devices do not exist anymore**~~
*    ~~Enable the plugin tab's "Done" and "Delete" buttons for gateway and non-gateway devices~~
*    ~~Properly format the Test button on the gateway plugin tab~~
*    ~~Figure out how to make the Test results display on the config tab live.~~
*    ~~Change gateway device tab page so all options are there, but display or hide depending on selection of device type~~
*    ~~Add a gateway selection selectbox to the device tab (rather than user type in the device ID), on selection, remove the device from the old gateway's devicelist if the old gateway exists and add it to the new gateway.  (also with this, do not delete orphaned devices when we delete the gateway, want to leave it open to add these orphaned devices to a different gateway)~~
*    ~~Add way to display incoming modbus data somewhere (maybe on device screen, may need UI hooks for that)~~
*    ~~Add modbus device graphics and associated statuses (independent from the returned value from modbus reads) such that we have (0 = unknown or no previous action (grey thing), 1 is previous action succeeded (green thing), 2 if timed out (yellow thing), red if failed (red thing, also show fail message, specific weird modbus error)~~
*    ~~Modbus devices should show up in event planner? IN the layout screen? (Homeseer things)~~ Get it for free by adding control actions to the devices

*    **Backend and API**
*    Option to expand string return from 4 registers (8 characters) to arbitrary number of registers via user input
*    ~~Seems like modbus polling is not just a ping. Seems also like it connects on the port and scans the registers for modbus devices from the device itself~~
*    ~~Add modbus write calls when user does an action on the device~~
*    ~~implement scratchpad to read scratchpad string and do appropriate actions on incoming data before displaying them somewhere~~
*    ~~Either add existing Modbus library (which hopefully has functions where you just give it the arguments harvested from the UI input page and it just works, or make my own~~
*    ~~Make the "test device" button work, maybe it's just a TCIP ping at the gateway's device~~
*    ~~connect the two sample devices, play with them with the free modbus viewers and editors, play with them with the existing modbus plugin. Make the SIID plugin interact with them correctly.~~
*    ~~Add a poll action which uses the poll interval associated with the gateway? Think the plugin API has something built in that I can use. Make sure to do in a way that is compatible with other API implementation, maybe with a switch at action start to detect if the device is a modbus gateway/device.~~
*    Make sure gateway zero-based and big-endian are working correctly


**Scratchpad**

*    Scratchpad it's own section
*    Per SIID instance (or maybe 1 total for all SIID instances) have a "Report" device to which all rules write their results, (stored in the Plugin specifc datastore maybe? something that steward can parse)
*    On main SIID page, new tab for "Add scratchpad rule"
*    Click button on tab, makes a new row for the rule. Able to name the rule here, type in the rule functions (like MODBUS calculator sith $(DevId) and #(DevId) and whatever
*    Each rule is a homeseer device that is otherwise invisible to the user, Gets picked up by the steward app. Need to coordinate with steward to see how this all lines up
*   Need to ask how they want the accumulator to function (add every poll? add every day? delete every month? Write 0 to device after value is added to prevent adding multiple times? How is the data stored in our specific accumulator device and how are we naming it for steward integration)


**REQ-01: Operating Systems**
*    Needs to run on Linux, Heard just needs to compile it for some package, starts with M

**REQ-02: Multiple Instances**
*    ~~Need to explore exactly what is wanted here.~~
*    License through homeseer per instance. Need settings per instance, devices per inst acne? 
*    ~~**NOTE SEEMS LIKE THIS DOESN'T WORK LIKE IT'S ASSUMED IT WILL IN THE DOCS. MAYBE DON'T DO THIS. CHECK WITH TEAM TO SEE WHY THEY WANT THIS AT ALL**~~

**REQ-08: Import & Export capabilities**
*    ~~Need to debug why imported modbus devices not showing up as associated to gateways, maybe not fixing ref ID mapping.~~
*    ~~Need to test working modbus devices, see if polling on imported devices works as intended like on exported devices.~~
*    ~~import devices from CSV, and export to CSV~~
*    Need to look for different columns depending on what sort of device
*    ~~Have ModGate, Mod Device,~~ maybe Bacnet.  Each needs different things
*    ~~All devices will have some in common though:~~
    * ~~**Things to Import COMMON**~~
     *~~Name, Floor, Room, Code, Address, StatusOnly, IsDimmage,HideDevice,DoNotLog,Voice Commands,Include in Pwer fail, UsePopup, Do Not Update time, User Access, Notes, (Anything in Config tab)~~
    * ~~Special Status conditions and actions (will need to make up a format for those)~`
    * ~~**Things to autofill given that it is a SIID device**~~
        ~~*Advanced tab stuff.  Extra store on a per type~~
    * ~~**Things Device Specific**~~
       *  ~~**Mod Gate**~~
          ~~*IP Port Poll Interval BigEnd ZeroBased Retries Timeout Delay Single or Multiple~~
      ~~* **Mod Device**~~
          ~~*Assoc Gateway, Type, SlaveID, Regaddress ,ret type, signed, Calculator string, display string, readonly device~~
*    Note there are things that we need (associated devices, buttons, associated images, other nonsense)  maybe export pickled device as a base64 string, not user vieweable but can be copied to other homeseers.  Maybe a csv with some nifty display information and then the actual object as base64, so can't change the devices from the csv but you can get a report on the devices...
*    Note also that there are things associated with the device that are Not associated with the device (Homeseer VSP nd VGp are located somewhere else, Seems like any export/import will be partial. Maybe should assume some defaults and export only specific SIID information... Rebuild it to defaults on import)
*   ~~Change SIID page layout so universal functions (Import export Scratchpad) live above the API tabs~~

 

**REQ-12: Axios will create a user guide that will be accessible from HomeSeer’s existing help function.**

**REQ-13: Provide comments in the source code so that future Siemens development teams can make changes if necessary.**
*    Need to organize the code better. Logic it up