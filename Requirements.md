# Generic requirements
* One I/O pin (with enabled weak pulldown on master)
* One PLL

# Master
One clock signal equal to bitrate x8 is required

# Slave
One PLL clock is required
* Bitrate x8 clock, clock input is bitrate div 2

Bitrate minimum is PLL clock in rate minimum x2

Minimum bitrate
* Lattice: 36 Mbit/s
* AMD: 20 Mbit/s
* Altera: ? Mbit/s