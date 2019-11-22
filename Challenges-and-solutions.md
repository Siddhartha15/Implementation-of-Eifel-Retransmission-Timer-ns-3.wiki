## Challenges 

### 1)RTT sampling rate
The RttsamplingRate is defined as the number of RTT samples takes per RTT divided by the sender’s load. In ns3 that
every segment is timed to measure the RTT. In this case, the RTT sampling rate is 1 if the receiver acknowledges every segment, and it is 1/2 if the receiver uses delayed ACKs In "standard" TCP implementations only one segment per flight is
timed, i.e., the RTT sampling rate is the reciprocal of the sender's load. But since ns3 has only one implementation of RTT Sampling Rate, the conditions for RTT sampling Rate cannot be applied.
We solved this by taking only one condition and assigning gain as ⅓.

### 2)Peak
In RTO-Eifel vs RTT-Eifel graph at time instant t=1.9 the RTO doubles, which is unlike the traditional RTO-Eifel algorithm. We found out that this was because of Karn’s Algorithm. Karn’s algorithm states that when there is timeout the RTO is doubled ( exponential timer backoff ). This prevents a clamped-RTO and. Since there is a timeout of RTO Karn’s algorithm is called and this is not a fault of the Eifel algorithm

### 3)ssThresh
The flight variable is calculated as the max( cwnd/2, ssThresh ) + 1. In ns3, the ssThresh is initially set to infinity( INT_MAX ). Therefore the above-mentioned equation cannot be used as the max (cwnd/2, ssThresh) will always be INT_MAX and INT_MAX + 1 is 0. We solved this problem by assigning flight to only one variable i.e; cwnd/2 + 1.

### 4)BytesinFlight
The flight variable can also be calculated using the function BytesInFlight() function defined in ns3, but as the BytesInFlight() has very large bounds i.e; ranges from 0 to 100000 it is not an ideal variable for calculating flight. We solved this problem by using using the cwnd as the variable that decided ssThresh value.

### 5)Starting RTO
The initial value of RTO in ns3 was coming out to be 3 which was a very large value compared to the nearby RTO values. The RTT value at t=0 is 0.09. Therefore at t=0, the difference between RTO and RTT value is very large. So in order to avoid this error, we calculate the starting RTO by calling the ‘SendEmptyPacket()’ function which gives the value of RTO at t=0s as 0.25s.   



