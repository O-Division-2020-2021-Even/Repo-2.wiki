# Motor Sizing and Battery Sizing
***
## DC MOTOR

* Force(F)= mg*coefficient of friction -----<1>

  Mass of the bot(m)=1.5Kg

  Coefficient of friction(μ) =0.45 (According to the Coefficients of friction table)

  Acceleration due to gravity (g) = 9.8m/s^2
 
  Using eq <1>

  F = (1.5*9.8)*0.45 = 6.615N

* Torque(τ)=F*(D/2) --------<2>
  
  Diameter (D)= 0.1m
  
  Using eq <2>
  
  τ = 6.615*(0.1/2) = 0.3307Nm

  considering the Factor of Safety, i.e, FOS=1.2, we have τ as,

  τ=0.3307*FOS=0.3307*1.2 = 0.3960Nm ----> Final Torque

  By comparing with the Table of Specifications, 

  We need a DC motor of 10RPM @12V, 2A

## Battery Sizing
***

|components|Quantity|Voltage|current|
|----------|--------|-------|-------|
|DC Motor|1|12V|2A|
|Arduino Uno|1|5V|1A|
|IR Sensors|2|5V each|1A|

Total Current Drawn is 4A/4000mA for atleast 1hr

Battery Requirement = Current Drawn* Time = 4000*1 =4000mAh

Therefore, We require a Battery of 4000mAh/4Ah, 12V to run our Bot for Atleast 1Hr.







  


