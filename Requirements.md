# Generic requirements
* One I/O pin (with enabled weak pulldown on master)
* One PLL

# Master
One clock signal equal to bitrate x8 is required

# Slave
Two clocks are required
* Bitrate x8 clock
* Bitrate clock (from the same PLL)

Bitrate minumu is PLL clock in rate minimum x2

Minimum bitrate
* Lattice: 36 Mbit/s
* AMD: 20 Mbit/s
* Altera: ? Mbit/s