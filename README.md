# rotary-flexible-joint-control
MATLAB/Simulink project comparing PID and LQR control of a rotary flexible joint under a load disturbance.The comparison covers position tracking, shaft twist &amp; disturbance recovery--I designed &amp; tuned cascaded P–PI controller, with outer position loop &amp; inner speed loop.In simulation,it brought arm back within ±2% of target about 0.1 Nm load step.
We built a robot arm in simulation. The arm has a springy joint between the motor and the arm, a bit like holding a fishing rod: when you move your hand, the rod bends before the tip follows.

We gave the arm one job:

Move smoothly from 0 to 1 radian (about 57°) between 1 s and 3 s.
Hold that position.
At 5 s, someone pushes on the arm (a load, like the arm picking up something heavy). Can it stay in place?

We tried two “brains” (controllers) on the same arm with the same job:

PID looks at the error (“how far am I from where I should be?”) and corrects it.
LQR looks at everything: where the motor is, where the arm is, how fast each is moving, and how much the spring is bent. Then it calculates the best voltage.
The results
What we measured	Simple meaning	PID	LQR	Winner
Tracking error	How far behind the arm falls while moving	0.375 rad	0.097 rad	🏆 LQR (4× better)
Settling time	How long it takes to stop at the target	0.98 s	0 s	🏆 LQR
Overshoot	Does it go past the target?	No	No	Tie
Twist	How much the spring bends (wobble)	0.130 rad	0.120 rad	Tie (LQR slightly)
Peak voltage	How hard the motor works	1.35 V	0.83 V	🏆 LQR (less effort)
Error after push	Does it return to position after being pushed?	0 (fully returns)	0.127 rad (stays pushed)	🏆 PID
Recovery time	How fast it comes back	about 1 s	never	🏆 PID

Score: LQR wins 3, PID wins 2, and 2 are ties.

Why each one wins, in simple terms

LQR is better at moving. It’s like a driver who watches the road, the speedometer and the mirrors all at once. Because it can see the spring bending, it moves the arm quickly without making it wobble. PID only watches the error, so it has to move more carefully, which is why it falls behind.

PID is better at holding position against a push. PID has a “memory” (the integral term). If the arm is pushed and stays off-target, PID keeps adding a little more voltage every moment until the arm is back. Plain LQR has no memory: it pushes back a fixed amount and stops, so the arm stays slightly off.

Robustness: what if the real arm is different?

Real arms never match the model exactly. So we kept both controllers the same and changed the arm:

Changed arm	What happened
Softer spring (30% weaker)	More wobble for both, but LQR wobbles less. Both still work.
Stiffer spring (30% stronger)	Less wobble for both. Both still work.
Heavier arm (50% more)	Almost no change. Both still work.

In every case, both controllers stayed stable. LQR stayed about 4× better at moving, and PID still fully recovered from the push.

Things that are the same for both (physics, not the controller)
When pushed, the spring bends by about 0.077 rad for both. That’s just the spring holding the load (load ÷ stiffness).
Holding against the push needs about 0.8 V for both. That’s what the motor needs to hold that weight.
Final verdict

LQR is the better controller for moving the arm. It’s more accurate, faster, gentler on the motor and causes less wobble, even when the arm is different from expected.

PID is better at holding position when something pushes on the arm, because its integral term “remembers” the error and keeps correcting until it’s gone.

Best of both: adding an integral term to LQR (called LQI) would give LQR’s smooth movement and PID’s ability to resist pushes. That’s a good “future work” point for the report.
