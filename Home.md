Welcome to the gazelle-javaclient wiki!

# Info
- A request takes less than a second.
- The rule is "no more than 5 requests every 10 seconds".

# The heartbeat hurts
- Each request increment by one the nbRequest counter.
- A scheduled task reset to zero nbRequest counter every 10 seconds.
- If nbRequest >= 5 the program waits.
- ???
- Lets 6 requests happen in 6s. 
```
0                   10                    [seconds]
| . . . . . . . . . | . . . . . . . . . |
    r         r r r   r r r               (r=request)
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
r w r w r     r w r       r       r w r   (r=request,w=wait)  
```
# The perfect match
- A counter of nbRequest.
- A lastReset variable (initialized to zero) which preserves the last time when nbRequest was set to zero.
- If durationSinceLastReset > 10s, nbRequest is set to zero and lastReset is set to now.
- If nbRequest >= 5 the program waits.
```
0                   10                  20       [seconds]
| . . . . . . . . . | . . . . . . . . . | . . .     heartbeat for scale
              r r r   r r   w w w r              (r=request,w=wait) 
              | . . . . . . . . . |
              0                   10             [seconds]  
```