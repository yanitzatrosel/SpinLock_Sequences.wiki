## Stimulus-Induced Rotary Saturation (SIRS)

The conventional SIRS pulse sequence is formed by a $90_{x}$ hard pulse, followed by a spin-lock ($SL_y$) pulse with a spin-lock duration (TSL), then another $90_{-x}$ hard pulse to bring back the magnetization vector. The preparation SL sequence finish with a gradient crusher, and followed by an EPI sequence as shown in figure below. 

![SIRS-PulseSequence1](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/35084654-48d8-43c2-ac85-dad354d825f6)

A simulation for the magnetization vector during the SL sequence is shown below. 

![3DmagnetSL](https://github.com/yanitzatrosel/SpinLock_BlochSimulation/assets/141436347/27ea525f-2c48-4ef4-b9ed-72d0f277cd95)
**Figure. Evolution of the magnetization vector during the spin-lock (SL) pulse. The magnetization precess around the x-axis.**

## SIRS in literature

* In 2003, Charagundla and coauthors compared two SL sequences to measure $T_{1\rho}$ imaging for tissues like organs, cartilages, muscles, neck neoplasm and brain. They used a conventional SIRS sequence as shown in this section. Additionally, they proposed another sequence to correct artifacts with a self-compensating SL pulse, which alternate the phase from y to -y halfway the SL time. However, this second sequence used adiabatic 90° pulses instead of the hard pulses. They found better results on the phantom with the adiabatic self-compensating spin-lock sequence. 