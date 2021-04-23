## General functions
**x.power_on()**:  
turns power supply on  
  
**x.power_off()**:  
turns power supply off
    
**x.set_power(status)**:  
wenn status==0 turns power supply off; wenn status==1 turns power supply on  
 
**x.get_power()**:  
returns the current power state (on(1)/off(0)) of the power supply

**x.get_protection_on()**:  
returns a not null value if OVP, OCP, OPP, OTP or SCP aktiv is  
  
## Power  
### Voltage functions

**x.set_voltage(value)**:  
sets voltage to the value
  
**x.get_set_voltage()**:  
returns the value that was last set by set_voltage or Manuel  
  
**x.get_voltage()**:  
returns the current output voltage  
  
### Current
  
**x.set_current(value)**:
sets current to the value  
  
**x.get_set_current()**:  
returns the value that was last set by set_current or Manuel  
  
**x.get_current()**:
returns the current output current  
  
### Watt
**x.get_watt()**:  
returns the current output wattich

## Protection  
### Over Voltage Protection (OVP)
**x.set_overvoltageprotection(value)**:  
sets overvoltageprotection to the value  
 
**x.get_set_overvoltageprotection()**:  
returns the value that was last set by set_overvoltageprotection() or Manuel  

**x.get_overvoltageprotection()**:  
returns a 1or0 that indicates if the OVP(OverVoltageProtection) is on(1) or off(0) 
  
### Over Current Protection (OCP)
**x.set_overcurrentprotection(value)**:  
sets the overcurrentprotection to value

**x.get_set_overcurrentprotection()**:  
returns the value that was last set by set_overcurrentprotection() or Manuel  
  
**x.get_overcurrentprotection**:  
returns a 1or0 that indicates if the OCP(OverCurrentProtection) is on(1) or off(0)  
  
### Over Power Protection (OPP)
**x.set_overpowerprotection(watt)**:  
sets the overpowerprotection to value  (32bis with 2 behind the .  )

**x.get_set_overpowerprotection()**:  
returns the value that was last set by set_overpowerprotection()

**x.get_overpowerprotection()**:  
returns a 1or0 that indicates if the OPP(OverPowerProtection) is on(1) or off(0)  

### Protection
**x.get_overtemperaturprotection()**:  
returns a 1or0 that indicates if the OTP(OverTemperatureProtection) is on(1) or off(0)  
  
**x.get_shortcircuitprotection()**:  
returns a 1or0 that indicates if the STP(ShortCircuitProtection) is on(1) or off(0)  
  
## Unusual functions  
**x.get_specification()**:
returns max V and max A (first half V, second half A) return exsample 3010 (30V; 10A)  
  
**x.get_tailclassification()**  
**x.get_decimalpointdigitcopacity()**  
  
### Slave address
**x.get_set_communicationaddress()**:  
returns the slave address of the power supply  

**x.set_communicationaddress(value)**:  
sets the power supplys slave address to value (max=250)  
**Waning**:  Add the moment you have to set it back manualy 