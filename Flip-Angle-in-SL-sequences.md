## How to calculate the flip angle

For a pulse, the flip angle $\theta$ (in radians) can be calculated by the equation,

$$ \theta = \gamma \int^{t_{SL}}_{0} B_1(t) dt $$

where

* $\gamma$ is the gyromagnetic ratio. For hydrogen nuclei, $\gamma$ is approximately 42.577 $MHz/T$.
* $B_1(t)$ is the amplitude of the magnetic field over time in Tesla (T).
* $t_{SL}$ is the duration of the spin-lock pulse. 

Since the pulse is rectangular so the equation (in radians), after the integral, would be,

$$ \theta = \gamma B_1 t_{SL} $$

For $40 Hz = 40 cycles/s$ and $ t_{SL} = 0.2 s $, the result number of cycles are 

$$ \theta = 8 cycles $$

However, the equation is in radians. For expressing the equation in degrees, then,

$$ \theta = \gamma B_1 t_{SL} 360^{\circ}/cycle $$

With previous parameters,

$$ \theta = 2880 ^{\circ} $$

However, **this result is NOT possible for the Bruker sequence**. 

## References

1. De Graaf, R. A. (2019). In vivo NMR spectroscopy: principles and techniques. John Wiley & Sons. Pages: 263-264.
2. https://mriquestions.com/what-is-flip-angle.html