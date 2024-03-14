## Pulse sequence


![SIRS-PhMod](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/7e152b66-8377-4b24-9ba6-bb0e2b70c1b9)


## Source Bruker code

For the source Bruker code click [here](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/blob/d09088b18e28a965cd95ebd1ffdfab9e0133cb94/ytSIRS_180PhaseMod_6.0.1.PvUserSrcMethod). The code was written in Paravision 6.0.1. The rectangular spin-lock was set at 40 Hz and 0.2 seconds. 

To change the spin-lock frequency, calculate the flip angle for the SL pulse using the equation:

$$ \theta = \gamma B_{SL} TSL = \omega_{SL} TSL $$

for $\omega_{SL} = 40 Hz$ and $TSL = 0.2 s$, the flip angle is $8^{\circ}$.

The SIRS pulse is written as: 

1. $90^\circ$ hard pulse with 'calculated' shape, with the 'conventional' algorithm,
1. 5 $ms$ delay
1. $40 Hz$ SL pulse with rectangular shape ($8^{\circ}$ flip angle),
1. 5 $ms$ delay,
1. $180^\circ$ hard pulse with 'calculated' shape, with the 'conventional' algorithm,
1. 5 $ms$ delay
1. $40 Hz$ SL pulse with rectangular shape ($8^{\circ}$ flip angle),
1. 5 $ms$ delay,
1. $90^\circ$ hard pulse with 'calculated' shape, with the 'conventional' algorithm,
1. delay ((SliceSpoilGradDur - riseTime)/1000.0),
1. gradient spoiler, 
1. EPI.

## 2D images taken with Bruker 7T (S4) and Water Phantom

### TSL 1 second

![12-3-SIRSPhMod40Hz](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/c14eebb0-4bf6-43c4-a221-ed239a9ee4fd)

