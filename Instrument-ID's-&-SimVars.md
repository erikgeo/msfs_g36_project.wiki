# WIP - List of Instrument ID's, SimVars, types

* LANDING_GEAR_Switch_ParkingBrake

### SWITCHES
* Battery 1 - ELECTRICAL_Switch_Battery_Master1 // ELECTRICAL MASTER BATTERY:1 // Bool
* Battery 2 - ELECTRICAL_Switch_Battery_Master2 // ELECTRICAL MASTER BATTERY:2 // Bool
* Alternator 1 - ELECTRICAL_Switch_Alternator1 // GENERAL ENG MASTER ALTERNATOR:1 // Bool
* Alternator 2 - ELECTRICAL_Switch_Alternator2 // GENERAL ENG MASTER ALTERNATOR:2 // Bool

* Avionics - ELECTRICAL_Switch_Avionics_Master // AVIONICS MASTER SWITCH // Bool (NOTE: Also linked to Electrical Circuit 22?)
* Pitot Heat - DEICE_Switch_PitotHeat // PITOT HEAT // Bool
* Prop De-ice - DEICE_Switch_Propeller // PROP DEICE SWITCH:1 // Bool

* Magnetos / Starter - ENGINE_Switch_Master1 // RECIP ENG LEFT MAGNETO:1 & RECIP ENG LEFT MAGNETO:2 // Bool

### LIGHTS
* Strobe - LIGHTING_Switch_Light_Strobe // LIGHT STROBE // Bool
* Beacon - LIGHTING_Switch_Light_Beacon // LIGHT BEACON // Bool
* Nav - LIGHTING_Switch_Light_Navigation // LIGHT NAV // Bool

* Panel Light - LIGHTING_Switch_Panel (Bugged? Doesn't hightlight) // LIGHT PANEL // Bool
* Taxi Light - LIGHTING_Switch_Light_Taxi // LIGHT TAXI // Bool
* Landing Light - LIGHTING_Switch_Light_Taxi // LIGHT TAXI // Bool

### TRIM
* Trim Wheel - HANDLING_Wheel_ElevatorTrim // ELEVATOR TRIM INDICATOR // Position 16k
* Trim Guage - HANDLING_Indicator_ElevatorTrim // ELEVATOR TRIM INDICATOR // Position 16k

### BUS1
* Bus 1 Volts - HTML:AS1000_PFD:Display // ELECTRICAL BATTERY BUS VOLTAGE:1 // volts