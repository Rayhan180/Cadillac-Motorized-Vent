<img width="1278" height="455" alt="image" src="https://github.com/user-attachments/assets/5feaacd8-a698-4d4e-8496-4585acb1d3bc" />


Motorized Vent Control for Cadillac. The UI has a draggable vent slider that lets the user select airflow direction. What made it complex was that the vent position in UI needed to stay perfectly synchronized with the actual physical motor position—and the motor has physical delays due to torque and mechanical resistance.

Problem (P1 Issue)

When users dragged the vent icon quickly, multiple request signals were generated within milliseconds. The motor responded more slowly due to torque load, creating a hardware–software mismatch.
This caused:

Repeated CAN requests
Vent moving back and forth
UI showing incorrect final position
This became a P1 defect, because the airflow direction felt unpredictable.

Timer solution: 
I logged every slider-drag event and compared:
UI drag frequency (fast: 30 ms between events)
Motor response frequency (slow: takes ~500–650 ms to adjust torque and settle)

From CAN traces and physical motor movement, I realized:
The motor physically cannot process every slider event at UI speed.
It actually needs roughly 500–650 ms to stabilize after each new direction command because of internal torque compensation.

I chose 600 ms because testing showed:
At <500 ms, the motor sometimes had incomplete torque stabilization
At >700 ms, UI felt sluggish
600 ms gave the perfect balance:
Motor fully settles
UI remains responsive
It directly matched the motor’s mechanical settling time, verified through CAN signal timestamps and physical movement observation.

My C++/Qt Implementation (A and B)
A: 600 ms “Vent Stabilization Timer”
Captures only the final drag position after user stops interacting
Ignores all rapid intermediate values
Eliminates unnecessary repeated requests
Syncs UI → Motor reliably

 B: “Clear Vent Drag Timer”
Whenever the user drags again, this timer resets
Ensures old requests are cancelled
Prevents overlapping delays or extended interactions
Guarantees clean start for every new user input

This fix:
Removed repeated CAN requests
Kept UI and motor positions perfectly in sync
Improved vent accuracy and airflow direction
Earned internal GM approval in software version 6.3
Closed the P1 defect and prevented future regressions
