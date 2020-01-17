# Left stick

- Make the slide pad on the left screen
- sends its input as a directional vector of length 0 to 1
- makes a player move in the game world by the directional vector, with non-snapped speed
- also store a unit vector in player indicating currently facing direction

# Action Button (Shoot Button / Stick)


- The right side of the screen can initiate attack, 
  - but later can be restricted to a smaller initiation area
- initiation area can be obstructed by other buttons, depending on priority
  - prepare for multiple action buttons
- drag slide pad to aim, but has dead zones
  - only start aiming when drag beyond certain distance
  - fires events each time it is dragged, 
    - with a directional vector indicating its aim, and
    - a boolean indicating if it is auto aim or manual aim
- releasing the slide pad makes another event, optionally executing the attack
  - shoot bullet at player current facing direction, or
  - manual shoot bullet at another direction


# References

## Brawl Stars

https://youtu.be/AARMKkRTOVI
https://youtu.be/okKyMGUXRmU

## Arena of Valor

https://youtu.be/-jB_rCdVsCM
https://youtu.be/MxdoTouk1fg

## Overcooked

## Unrailed

