## Outside Panel
Each floor has an 'outside panel' with an up and down button.
* Pressing the up button calls the elevator and indicates that the rider is heading up.
* Pressing the down button calls the elevator and indicates that the rider is heading down.
* Destination floor and direction-to-travel are placed in the 'floor queue

## Inside Panel
Each elevator has a 'inside panel' that contains a list of buttons for each floor that it can travel to.
* Something

## Elevator Called
* Each elevator has a queue of floors that it will travel to.
* Each elevator is aware of it's present floor location.
* Each elevator has a state: **idle** or **in transit**.
* Each elevator is aware of it's 'in transit' direction: **up** or **down**.

### Idle 
It will determine the direction of the floor called for the first (oldest) floor in queue based on its idle location
* Its state will become in transit.
* Update its 'registered floor' to the present floor
* It will move to its destination.


### In Transit
It will stop at a floor en route to it's destination if:
* The floor is between its last 'registered floor' (floor that it has 'binged') and the destination.
* *And* The 'called floor direction' is the same as it's present direction.

It will add the called floor to it's queue if:

