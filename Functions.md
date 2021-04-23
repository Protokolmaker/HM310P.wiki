## General functions
**x.power_on()**:  
turns power supply on  
  
**x.power_off()**:  
turns power supply off
    
**x.set_power(status)**:  
wenn status==0 turns power supply off; wenn status==1 turns power supply on  
 
**x.get_power()**:  
returns the current power state (on/off) of the power supply
  
## Voltage functions

**x.set_voltage(value)**:  
sets voltage to the value
  
**x.get_set_voltage()**:  
returns the value that was last set by set_voltage or Manuel  
  
**x.get_voltage()**:  
returns the current output voltage  
  
## Current
  
**x.set_current(value)**:
sets current to the value  
  
**x.get_set_current()**:  
returns the value that was last set by set_current or Manuel  
  
**x.get_current()**:
returns the current output current  
  
## Watt
**x.get_watt()**:  
returns the current output wattich

## Protection  
### Over Voltage Protection (OVP)
**x.set_overvoltageprotection(value)**:  
sets overvoltageprotection to the value  
 
**x.get_set_overvoltageprotection()**:  
returns the value that was last set by set_overvoltageprotection or Manuel  

**x.get_overvoltageprotection()**:  
returns a 1or0 that indicates if the OVP(OverVoltageProtection) is on(1) or off(0) 
  
### Over Current Protection (OCP)
  