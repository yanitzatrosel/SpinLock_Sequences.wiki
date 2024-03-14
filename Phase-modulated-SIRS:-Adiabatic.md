# Version 1

## Pulse sequence


![SIRS-PhMod-Adiab](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/fa717930-46e8-45d3-bf02-6880f75a014f)


## Source Bruker code

For the source Bruker code click [here](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/blob/d09088b18e28a965cd95ebd1ffdfab9e0133cb94/ytSIRS_180AdiabPhMod_6.0.1.PvUserSrcMethod). The code was written in Paravision 6.0.1. The rectangular spin-lock was set at 40 Hz and 0.2 seconds. 

To change the spin-lock frequency, calculate the flip angle for the SL pulse using the equation:

$$ \theta = \gamma B_{SL} TSL = \omega_{SL} TSL $$

for $\omega_{SL} = 40 Hz$ and $TSL = 0.2 s$, the flip angle is $8^{\circ}$.

The SIRS pulse is written as: 

1. $90^\circ$ adiabatic pulse with 'calculated' shape, with the algorithm 'AfpDown'. The 'AfpDown' algorithm is adiabatic with sweep frequency from high to low,
1. 5 $ms$ delay
1. $40 Hz$ SL pulse with rectangular shape ($8^{\circ}$ flip angle),
1. 5 $ms$ delay,
1. $180^\circ$ hard pulse with 'calculated' shape, with the 'conventional' algorithm,
1. 5 $ms$ delay
1. $40 Hz$ SL pulse with rectangular shape ($8^{\circ}$ flip angle),
1. 5 $ms$ delay,
1. $90^\circ$ adiabatic pulse with 'calculated' shape, with the algorithm 'AfpDown',
1. delay ((SliceSpoilGradDur - riseTime)/1000.0),
1. gradient spoiler, 
1. EPI.

## 2D images taken with Bruker 7T (S4) and Water Phantom

### TSL 1 second

![13-3-SIRSPhModAdiab40Hz](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/e3bdad1b-04f9-4677-8e12-1b42eb6d7587)


# Version 2

## Pulse sequence version 2


![SIRS-PhMod-Adiab2](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/260d92af-2ce3-41ef-9a6a-a32808c0971f)


## Source Bruker code

For the source Bruker code click [here](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/blob/d09088b18e28a965cd95ebd1ffdfab9e0133cb94/ytSIRS_180Adiab2PhM_6.0.1.PvUserSrcMethod). The code was written in Paravision 6.0.1. The rectangular spin-lock was set at 40 Hz and 0.2 seconds. 

To change the spin-lock frequency, calculate the flip angle for the SL pulse using the equation:

$$ \theta = \gamma B_{SL} TSL = \omega_{SL} TSL $$

for $\omega_{SL} = 40 Hz$ and $TSL = 0.2 s$, the flip angle is $8^{\circ}$.

The SIRS pulse is written as: 

1. $90^\circ$ adiabatic pulse with 'calculated' shape, with the algorithm 'AfpDown'. The 'AfpDown' algorithm is adiabatic with sweep frequency from high to low,
1. 5 $ms$ delay
1. $40 Hz$ SL pulse with rectangular shape ($8^{\circ}$ flip angle),
1. 5 $ms$ delay,
1. $180^\circ$ adiabatic pulse with 'calculated' shape, with the algorithm 'AfpDown',
1. 5 $ms$ delay,
1. $40 Hz$ SL pulse with rectangular shape ($8^{\circ}$ flip angle),
1. 5 $ms$ delay,
1. $90^\circ$ adiabatic pulse with 'calculated' shape, with the algorithm 'AfpDown',
1. delay ((SliceSpoilGradDur - riseTime)/1000.0),
1. gradient spoiler, 
1. EPI.

## 2D images taken with Bruker 7T (S4) and Water Phantom

### TSL 1 second

![14-3-SIRSPhModAdiab40Hz-2](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/083e36f6-3290-49d8-b538-f66a689226a7)

