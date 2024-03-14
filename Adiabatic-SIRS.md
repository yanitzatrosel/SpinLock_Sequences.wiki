## Pulse sequence

The adiabatic Stimulus-Induced Rotary Saturation (SIRS) pulse sequence is formed by a $90_{x}$ adiabatic pulse that goes from high frequency to lower frequency (also known as AHP or Adiabatic half-passage), followed by a spin-lock ($SL_y$) rectangular pulse with a spin-lock duration (TSL), then another $90_{-x}$ adiabatic AHP pulse to bring back the magnetization vector. The preparation SL sequence finish with a gradient crusher, and followed by an EPI sequence as shown in figure below. 

![SIRSAdiab-PulseSequence](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/afb26e38-b404-4952-98c4-07838dd1fcdc)

## Source Bruker code

For the source Bruker code click [here](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/blob/d09088b18e28a965cd95ebd1ffdfab9e0133cb94/ytSIRS_Adiab40Hz_6.0.1.PvUserSrcMethod). The code was written in Paravision 6.0.1. The rectangular spin-lock was set at 40 Hz and 0.2 seconds. 

To change the spin-lock frequency, calculate the flip angle for the SL pulse using the equation:

$$ \theta = \gamma B_{SL} TSL = \omega_{SL} TSL $$

for $\omega_{SL} = 40 Hz$ and $TSL = 0.2 s$, the flip angle is $8^{\circ}$.

The SIRS pulse is written as:

1. $90^\circ$ adiabatic pulse with 'calculated' shape, with the algorithm 'AfpDown'. The 'AfpDown' algorithm is adiabatic with sweep frequency from high to low,
1. 5 $ms$ delay
1. $40 Hz$ SL pulse with rectangular shape ($8^{\circ}$ flip angle),
1. 5 $ms$ delay,
1. $90^\circ$ adiabatic pulse with 'calculated' shape, with the algorithm 'AfpDown',
1. delay ((SliceSpoilGradDur - riseTime)/1000.0),
1. gradient spoiler, 
1. EPI.


## Results measured with Bruker 7T in water phantom

### TSL 200 ms

![10-SIRSAdib](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/8eef82a0-6af0-4bb6-ad5d-fd0239af117d)
![10-SIRSAdib(2)-tsl200](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/e707af59-e8bc-442f-bf6f-919d93bb4eed)

### TSL 300 ms

![9-SIRSAdib](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/3f1b2265-fce4-449a-8712-dac6cdccf48e)
![9-SIRSAdib(2)-tsl300](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/dc264e54-b6a5-4519-aa79-e1bae6aaca80)

### TSL 1 second

![11-3-SIRSAdiab40Hz](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/9f41c7cc-641e-439b-993f-a43fe0afd149)

