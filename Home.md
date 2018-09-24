**Definitions and preliminary discussion**
0)    
For simplicity, we will refer to both callers and riders of the elevator as riders.  Each rider will have a "fatigue function" which is the count of floors the elevator travels after the rider makes his or her call and gets on the elevator plus the number of floors the elevator travels after the rider gets on the elevator and gets off.  If the elevator is between floors, f(i) will round to the integer that maximizes f(i).  If we can minimize f(i) for each rider, we can minimize the total fatigue of all riders.  Observe that a rider is effectively still a caller when he or she gets on the elevator as he or she will push a button to go to another floor, if that call has not already been made, which may or may not be floor 0.  So, we do not require that the elevator always goes to floor 0.  However, "loops" can still be avoided, as follows below...

**Rules**

0) 
The Ground floor is labelled floor 0, next higher floor is labelled floor 1 and so on.  This should reduce confusion in discussion.

1)

Loop are to be avoided, i.e., a case where the elevator never reaches floor 0.

1a)    
Loops are avoided in the following manner.  If the elevator is travelling up/down, it will continue to travel up/down until all calls above/below its current location at the time of a rule check are handled. In other          words, the elevator will never change direction once it has started moving in a particular direction.  Rule checks occur whenever an elevator stops at a floor or whenever a call is made.
2)    
The carrying capacity of the elevator can never be exceeded.

3)

Calls occur discretely, i.e., exactly 1 call can be placed at 1 time.
4)

Calls are placed in a priority queue as follows --

4a)    

If a call is placed and no other calls have been placed and the elevator is stopped at a floor, the elevator moves towards that call.
    
4b)    

If the elevator is moving up and a call is placed above its current location and all other relevant rule checks have passed, that call will be placed in the priority queue according to the order of existing calls in the queue.  

Example 0.  The elevator is travelling up and is in between floors 2 and 3 and has call at 5 in the queue and a call is then made for floor 4.  The elevator will then stop at floor 4 and load or unload riders, assuming the carrying capacity rule is not violated.  It will then proceed to floor 5 and load or unload riders, assuming the carrying capacity rule is not violated.  If the elevator is now empty and no calls have been made, the elevator will stay at floor 5 awaiting the next call.  If the elevator were not empty, i.e., a rider got on, a call would necessarily had to have been then made to indicate to which floor the rider(s) wish(es) to travel.  Whether or not the elevator were empty, a call could be made from another floor by a potential rider or riders.  Rule (4a) is also checked at this time and rule (1a) becomes relevant again.

Example 1.  The elevator is travelling up and is in between floors 2 and 3 and has a call at floor 5 and a call is made for floor 7.  The elevator will stop at 5 and load or unload riders, assuming the carrying capacity rule is not violated and then will continue to floor 7 to load or unload riders.  If no calls are made, i.e., the elevator is empty and no calls have been made, the elevator will stay at floor 5 awaiting the next call.  If the elevator were not empty, i.e., a rider got on, a call would necessarily had to have been then made to indicate to which floor the rider(s) wish(es) to travel.  Whether or not the elevator were empty, a call could be made from another floor by a potential rider or riders.  Rule (4a) is also checked at this time and rule (1a) becomes relevant again.

It should be clear how analogous reasoning can be applied when the elevator is traveling down.

**Issues**

The obvious issue is how to prioritize calls when the carrying capacity ruled may be at risk of violation.  It seems conceivable that at each point where rule check occurs, the carrying capacity could be evaluated and decremented to allow for the highest priority caller to be allowed to load, but this assumes that there is exactly 1 highest priority caller.  It seems like the only way around this is to give the carrying capacity rule higher priority than the priority queue for loading.  For example, if there is a caller at the top of the queue but the elevator is already at carrying capacity, this caller cannot be allowed to be board until space becomes available.  So he or she may be effectively pushed down in the queue if other calls are made that conform to the other rules above.  Other accommodations seem too convoluted to be feasible.  For example, if some number of callers c are waiting at floor r and the elevator arrives at floor but is at carrying capacity, we could conceivably remove enough riders to accommodate the number of callers c, but it's immediately clear how the removed riders would be moved around in the queue.  Are they now at the top of the queue?  If so, how is that affected by the other existing rule checks to be applied?  Similar questions occur if they're placed at the back of the queue.  What is some of these removed riders were going up and some were going down?  How is that accounted for?  Observe that this is possible in principle, as there are cases where a rider who wants to go down will load and go up temporarily, as the higher priority may be to go up first...

**Minimization speculation**

If the carrying capacity issue doesn't occur, it seems f(i) is minimized for each rider and therefore the total fatigue is minimized.  This appears to minimize the (linear) distance travelled also by the riders.  I can't prove this yet, but it seems like being able to reverse direction could just be re-mapped in an all up - all down manner.  For example, let's say you have this sequence of elevator moves: UP-UP-UP-DOWN-UP-DOWN-DOWN-UP.  Each move is a move of 1 unit (floor) in some direction, so you can re-order the moves like this for purposes of counting = measuring -- UP-UP-UP-UP-DOWN-DOWN-DOWN.  In other words, these two sequences of moves are different, but the number of moves = distance travelled is constant.  But it seems easier to analyze the problem when the moves sequence is constrained as in the latter case.

Let's go back to example (0).  Let us assume the elevator was at floor 0.  2 riders get on and make a call for 5.  In other words, 2 riders get on and they want to travel to floor 5.  At this point each of their f(i) is 0, and the maximum of each of their f(i) is 5 (as they will get off at floor 5 and not earlier or later due to the rules imposed).  in other words, they will necessarily get off on floor 5 (as this is defined into the example), and this is the minimum value their total f(i) can have.  Once the elevator gets between floors 2 and 3, a call is made for floor 4.  So the elevator eventually stops at floor 4 and let us assume 1 rider boards there.  When the call was made this rider was on floor 4 had f(i) of 2  (see above for more on this).  There is no way to minimize f(i) here, so we maximize it to account for the worst case.  By using a worst case approach, we at least know that the only thing we could do in theory here is improve the result, which seems good, as it is basically uncertain.  In other words, no one could complain that it could be worse in this situation.  So when the stop is made at 4, there is currently total f(i) of 12 -- 4 rider fatigues for the 2 initial riders and 4 caller fatigues for the caller.  If the caller can board, let's first assume he or she does.  The elevator goes to 5 and the two 5 riders get off.  The total rider fatigue is 15 before the two initial riders get off, but once they do, it's reduced to 5.  The rider who got on on floor 4 may also get off on floor 5, which would would then reduce the total fatigue to 0.  If he or she returns to 4, that would be non-sensical evidently, so we rule that out as a possibility.  If he or she gets off at 3, say, then total fatigue is reduced to 0 and the total fatigue amassed by this rider will have been 7.  Observe that if the rider on floor 4 had not gotten on at floor 4, the elevator would have proceeded to floor 5, where the two initial riders would have gotten off.  As the elevator then travels to floor 5 and there are no more calls by the example, the elevator then returns to floor 4 and the caller there then gets on.  At this point f(i) for this caller has accumulated to 6.  If this caller gets on and travels to floor 3 and gets off there, his or her f(i) will be 7, which is the same result as before.  So whether a caller gets on and rides or waits and rides later, his or her f(i) does not change.  And observe that the elevator could not have travelled a shorter distance for any of the 3 riders, so that each of their f(i) is minimized and so the total is minimized.  At least, this reasoning seems correct to me.

Of course, stopping could be considered contributing to rider fatigue also.  It seems like it could be incorporated into the analysis, but I'm not sure it would be worthwhile...

**Conclusion**

That's what I have at this point.  Maybe you can try to think of some counter-examples or improvements.  The only difficulty or counter-example I see is in the Issues section.  At this point, intuition tells me that total f(i) is minimized and so total distance travelled for riders in the elevator is minimized also, which I think is the relevant quantity we want to minimize.  Obviously, I have not proven that, but a proof seems sketched out, more or less, in the analysis.  Again, this is assuming the carrying capacity issue is ruled out.  In practice, it seems unlikely to occur, although possible...  It may seem redundant to introduce the concept of rider fatigue as that seems to be computationally equivalent to distance travelled by riders, but I feel like it has some merit as, again, I think the chief issue to account for the riders and their psychology. I guess it's a matter of perspective and maybe it unnecessarily complicates things, but maybe not...