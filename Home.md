Welcome to the gazelle-javaclient wiki!

# Pre-info
A request takes less than a second.
The rule is "no more than 5 requests every 10 seconds".

# The heartbeat hurts
- Each request increment by one the nbRequest counter.
- A scheduled task reset to zero nbRequest counter every 10 seconds.
- If nbRequest >= 5 the program waits.
- ???
- Lets 6 requests happens in 6s. 
```
0                   10                    [seconds]
| . . . . . . . . . | . . . . . . . . . |
              r r r   r r r
              | . . . . . |             
              0           6               [seconds]          
```
# Do you even math
- We know math (or do we?) thus: 5 r (requests) / 10 s (seconds) = 1 r / 2 s
- If durationSinceLastRequest < 2s, the program waits
- ???
- Enjoy the delay.
```
0                   10                    [seconds] 
| . . . . . . . . . | . . . . . . . . . |
r   r   r   r   r  
```
# The perfect match
- A counter of nbRequest
- If nbRequest >= 5 the program waits.
- If durationSinceLastRequest > 10s, nbRequest is set to zero.
```
0                   10                  20       [seconds]
| . . . . . . . . . | . . . . . . . . . | . . .     heartbeat for scale
              r r r   r r                   r  
              | . . . . . | . . . . . . . . |           
              0           6                 15 [seconds]   
                        | . . . . . . . . . |
                        0                   10 [seconds]  
```