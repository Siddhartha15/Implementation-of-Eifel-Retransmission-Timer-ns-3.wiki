* DELTA<sub>E</sub> = RTT<sub>Sample</sub> \- SRTT<sub>E</sub>

* FLIGHT<sub>E</sub> = MAX(SSTHRESH, CWND/2) + 1

* GAIN<sub>E</sub> = 1/FLIGHT<sub>E</sub> , if RTT Sampling Rate = 1

* GAIN<sub>E</sub> = 2/FLIGHT<sub>E</sub> , if RTT Sampling Rate = 1/2

* GAIN<sub>E</sub> = 1/3 , if 1 RTT Sample per RTT

* Negation(GAIN<sub>E</sub>) =  GAIN<sub>E</sub> , if  (DELTA<sub>E</sub> - RTTVAR<sub>E</sub>) >= 0

* Negation(GAIN<sub>E</sub>) =  GAIN<sub>E</sub><sup>2</sup> , if  (DELTA<sub>E</sub> - RTTVAR<sub>E</sub>) < 0

* SRTT<sub>E</sub> = SRTT<sub>E</sub> + GAIN<sub>E</sub> * DELTA<sub>E</sub>

* RTTVAR<sub>E</sub> =  RTTVAR<sub>E</sub> + Negation(GAIN<sub>E</sub>) * (DELTA<sub>E</sub> - RTTVAR<sub>E</sub>), if  DELTA<sub>E</sub> >= 0

* RTTVAR<sub>E</sub> =  RTTVAR<sub>E</sub> , if  DELTA<sub>E</sub> < 0

* RTO<sub>E</sub> =  MAX((SRTT<sub>E</sub> + (1/GAIN<sub>E</sub>) * RTTVAR<sub>E</sub>) `, RTT<sub>Sample</sub> + (2 * ticks))