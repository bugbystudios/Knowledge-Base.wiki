### NOT SWITCHING FROM CHASE TO ATTACK STATE

The enemy(wolf) after being in the attack state, chases the player if the player is out of the attacking range and in the chasing range. Then even though the player gets back to the attacking range, the enemy keeps running on the spot(still in the chase state) without switching to the attack state.


Fix: the problem was with the stopping distance of the navmesh agent. A stopping distance value of less than 1 proved to be working. 
