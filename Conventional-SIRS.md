## Pulse sequence

The conventional Stimulus-Induced Rotary Saturation (SIRS) pulse sequence is formed by a $90_{x}$ hard pulse, followed by a spin-lock ($SL_y$) pulse with a spin-lock duration (TSL), then another $90_{-x}$ hard pulse to bring back the magnetization vector. The preparation SL sequence finish with a gradient crusher, and followed by an EPI sequence as shown in figure below. 

1. The sample is allowed to come to an equillibium with a delay (d1: 1-5*T1).
1. A $90^\circ$ hard pulse is applied in x direction, which will nutate the resulting magnetization in y (xy-plane).
1. A phase-shifted rectangular spin-lock pulse is applied in y direction. TSL corresponds to the duration time for the SL pulse. TSL depends on the T2 value for the tissue of interest.
1. A second $90^\circ$ hard pulse is applied in -x direction, which nutate the magnetization in a complex position.

![SIRS-PulseSequence1](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/35084654-48d8-43c2-ac85-dad354d825f6)

A simulation for the magnetization vector during the SL sequence is shown below. 

![3DmagnetSL](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/27ea525f-2c48-4ef4-b9ed-72d0f277cd95)
**Figure. Evolution of the magnetization vector during the spin-lock (SL) pulse. The magnetization precess around the x-axis.**


## Source Bruker code

For the source Bruker code click [here](https://drive.google.com/file/d/10nZqmZ7jmx_JrB-4gV8mGuLT42Ebr-pe/view?usp=share_link). The code was written in Paravision 6.0.1. The rectangular spin-lock was set at 40 Hz and 0.2 seconds. 

To change the spin-lock frequency, calculate the flip angle for the SL pulse using the equation:

$$ \theta = \gamma B_{SL} TSL = \omega_{SL} TSL $$

for $\omega_{SL} = 40 Hz$ and $TSL = 0.2 s$, the flip angle is $8^{\circ}$.

The SIRS pulse is written as: 

1. $90^\circ$ hard pulse with 'calculated' shape. The calculated shape uses the 'conventional' Shiner Le Roux algorithm,
1. 5 $ms$ delay
1. $40 Hz$ SL pulse with rectangular shape ($8^{\circ}$ flip angle),
1. 5 $ms$ delay,
1. $90^\circ$ hard pulse with 'calculated' shape,
1. delay ((SliceSpoilGradDur - riseTime)/1000.0),
1. gradient spoiler, 
1. EPI.


## SIRS in literature

* In 2003, Charagundla and coauthors compared two SL sequences to measure $T_{1\rho}$ imaging for tissues like organs, cartilages, muscles, neck neoplasm and brain. They used a conventional SIRS sequence as shown in this section. Additionally, they proposed another sequence to correct artifacts with a self-compensating SL pulse, which alternate the phase from y to -y halfway the SL time: $90_x-SL_{y/2}-SL_{-y/2}-90_{-x}$. However, this second sequence used adiabatic 90° pulses instead of the hard pulses. They found better results on the phantom with the adiabatic self-compensating spin-lock sequence. The SL pulse is rectangular.
* Following Charangundla and coauthors research, Witschey _et al_ (2007) proposed four difference versions of the spin-lock sequence. Their idea was to remove the artifacts from $B_0$ and $B_1$ field inhomogeneities. They described mathematically the magnetization for each sequence case. The SL pulse is rectangular. They measured each sequence with a phantom at different RF field strength. They also measured brain image at 3T, however it was not measured for direct brain activation. The best results were using $B_0$ and $B_1$ insensitive. The pulse sequences they used were:
	> * Conventional SL sequence: $90_x-SL_y-90_{-x}$. This pulse sequence is sensitive to variations of the fields $B_0$ and $B_1$.
	> * $B_1$ insensitive SL: $90_x-SL_{y/2}-SL_{-y/2}-90_{-x}$. Introduced by Charagundla et al. The self-compensating SL flip remove the signal dependence on B1.
	> * $B_0$ insensitive SL: $90_x-SL_{y/2}-180_y-SL_{-y/2}-90_{-x}$.
	> * $B_0$ and $B_1$ insensitive SL: $90_x-SL_{y/2}-180_{-y}-SL_{-y/2}-90_x$, where the final 90 degree pulse position the final magnetization along $-z$ instead of $+z$ axis. 

* In 2008, Witzel _et al_ proposed the Stimulus-Induced Rotary Saturation (SIRS) to measure directly neuronal currents. The MRI pulse sequence for the SL goes $90_x-SL_y-90_{-x}$. The SL pulse is rectangular. The method can be used in standards high-field MR instrumentation. Results are based on Bloch equation simulation, phantom experiment, and human brain scan using the SL sequence, however it was not tested in brain activation.
* Halpern-Manners _et al_ tested different SL sequences in 2010. They used the conventional SIRS $90_x-SL_y-90_{-x}$ sequence, during the SL. They also used a ramped SL with an increasing resonant power (from 70% to 130%). And finally, they also tested a phase-modulated SL $90_x-SL_{y/2}-180_y-SL_{-y/2}-90_{-x}$. Their experiments are done on phantom. They found that the ramped and phase modulated SL enhanced the sensitivity of the experiment.
*  

## 2D images taken with Bruker 7T (S4) and Water Phantom


### T2 Rare experiment

![2-T2RARE](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/986a8c64-8df5-427e-8ed2-9af0dcc38003)


### SIRS measured with TSL at 200 ms

![4-SIRS](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/aecfa0d6-eb77-471f-ad68-a1e7417e638b)

![4-SIRS(2)-tsl200](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/cd6307e0-4967-4de4-9a05-86182ec5796d)

### SIRS measured with TSL at 1 second

![10-3-SIRS40Hz](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/33678bbf-7d24-4646-b077-0482217e49fc)

### Comparison EPI and SIRS

**Sample: Water**
![Water_ImageSize](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/8aeff183-221a-43aa-a4bf-1e7475388ace)

![Water_TSL](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/7bdb377a-a686-40e3-9d83-d7bcd712da8f)

**Sample: Bruker blue phantom**

![BluePhantom-ImageSize](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/76b334be-a34f-4ea8-b34b-1b97df36cb4f)

![BluePhantom-TSL](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/22e9cd61-7d60-476c-8077-fffc71714601)

*Antenna dipole phantom*

![Comp-5V-63 4mA](https://github.com/yanitzatrosel/SpinLock_Sequences/assets/141436347/7cd0be3a-576a-4bab-a88c-5a72daa8b5ec)
Figure. Comparison of EPI and SIRS with function generator off or on. The frequency was setup at 40 Hz. The sine signal had a 5 V amplitude peak-to-peak and 63.4 mA. 



![Comp-100mV-1 44mA](https://github.com/yanitzatrosel/SpinLock_Sequences/assets/141436347/a59553b2-9782-402f-af7d-f3ff0020b0f7)
Figure. Comparison of EPI and SIRS with function generator off or on. The frequency was setup at 40 Hz. The sine signal had a 100 mV amplitude peak-to-peak and 1.44 mA.


 
![Comp-50mV-0 66mA](https://github.com/yanitzatrosel/SpinLock_Sequences/assets/141436347/8f3e16c4-bec0-4ee0-a2d1-41b76007e39e)
Figure. Comparison of EPI and SIRS with function generator off or on. The frequency was setup at 40 Hz. The sine signal had a 50 mV amplitude peak-to-peak and 0.66 mA.

