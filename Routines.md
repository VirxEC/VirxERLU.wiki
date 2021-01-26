# util/routines.py

## Aerial(self, intercept_time, targets=None, fast_aerial=True)

Double jumps then boosts up into the air on a flight path towards `intercept_time` and hits it towards the target. If no target is defined, then the bot will just hit the ball.

Can hit the ball above 300uus.

Uses a lot of boost. Depending on the situation, it can hit the ball very hard. Fairly accurate, but it might hit the ball a little higher than expected.

+ `intercept_time` - A number.
+ `targets` - A tuple of [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s that are the left-most target and the right-most target. If no target is given, then it will hit the ball straight.
+ `fast_aerial` - A boolean. When `True`, a double jump will be performed to takeoff. When `False`, the dodge is saved for when the bot nears the ball.

### update(self, shot)

This updates the current shot with new target location information.

`shot` - An instance of `Aerial`

## double_jump(self, intercept_time, targets=None)

Uses both the initial jump and the dodge to gain height, then hits the ball at `intercept_time` towards the target. If no target is defined, then the bot will just hit the ball.

Can hit the ball when it's between 250uus and 551uus.

Uses a modest amount of boost, but boost isn't required. When available, it will use it to get to the ball faster and hit it harder. Can't hit the ball very hard. Isn't very accurate.

+ `intercept_time` - A number.
+ `targets` - A tuple of [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s that are the left-most target and the right-most target. If no target is given, then it will hit the ball straight.

### update(self, shot)

This updates the current shot with new target location information.

`shot` - An instance of `double_jump`

## jump_shot(self, intercept_time, targets=None)

Uses the initial jump to gain height (if needed) then uses it's dodge to hit the ball with power in a certain direction at `intercept_time` towards `targets`. If no target is defined, then the bot will just hit the ball.

Can hit the ball from the ground up to 300uus, and can hit the ball while driving backwards.

Uses a modest amount of boost, but boost isn't required. When available, it will use it to get to the ball faster. Will hit the ball very hard, if given the opportunity. Extremely accurate, when given enough time.

+ `intercept_time` - A number.
+ `targets` - A tuple of [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s that are the left-most target and the right-most target. If no target is given, then it will hit the ball straight.

### update(self, shot)

This updates the current shot with new target location information.

## ground_shot(self, intercept_time, targets=None)

Drives at the ball and hits it. It doesn't get any simpler! This routine is much more reliable than [`short_shot`](https://github.com/VirxEC/VirxERLU/wiki/Routines#short_shotself-target).

+ `intercept_time` - A number.
+ `targets` - A tuple of [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s that are the left-most target and the right-most target. If no target is given, then it will hit the ball straight.

### update(self, shot)

This updates the current shot with new target location information.

`shot` - An instance of `jump_shot`

## short_shot(self, target)

Uses flips, boost and throttle to driving at the ball and hit it. Estimates a intercept location on it's own, and it will climb walls to reach the ball.

It can only hit the ball when it's very close to the ground.

Uses a modest amount of boost, but boost isn't required. When available, it will use it to get to the ball faster. Will hit the ball semi-hard if it's lucky. If it's on the right side of the ball, it's kind of accurate.

+ `target` - A tuple of [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s that are the left-most target and the right-most target.

## atba(self, exit_distance=500, exit_flip=True)

Removed. Use [`short_shot`](https://github.com/VirxEC/VirxERLU/wiki/Routines#short_shotself-target) instead.

## goto(self, target, vector=None, brake=False, slow=False)

Goes towards the stationary `target`, and tries to face `vector`. Brakes to slow down the bot right on the location, if `brake` is `True`.

+ `target` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `vector` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector). If `None`, then the bot will just go towards `target`.
+ `brake` - A boolean. If `True`, it will do a bit of math to determine the exact point to start braking that will have the bot stop extremely close to `target`.
+ `slow` - A boolean. If `True`, it forces the car to slow down a bit when it gets close to `target`.

## retreat(self)

Brings the bot back to it's goal. If there's more than 1 bot on it's team, it will compensate.

### is_viable(self, agent)

Returns whether or not the routine will pop as soon as it's put in the stack.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.

## shadow(self)

If used in the offensive zone, it puts the bot in the ideal position to put the ball into the goal.

If used in the defensive zone, it puts the bot in the ideal position to prevent the ball from going into the goal.

### is_viable(self, agent)

Returns whether or not the routine will pop as soon as it's put in the stack.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.

## goto_boost(self, boost)

Uses `goto`'s pathfinding, but has a few extra triggers related to boost pads.

+ `boost` - A [`boost_object`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boost_object). [See `boosts` under `VirxERLU` in `utils/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boosts).

## generic_kickoff(self)

Drives at the ball with a full throttle while boosting. Flips into it when it gets close. Pops after 3 seconds.

## wave_dash(self, target=None)

Does a wave dash towards direction of target. If a target isn't specified, it will default to a forwards wave dash.

Diagonal wave dashes aren't supported.

`target` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector) in local coordinates to wave dash towards. [See `local_location` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#local_locationself-location).

## flip(self, vector, cancel=False)

Flips towards `vector`.

+ `vector` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector) in local coordinates to flip towards. [See `local_location` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#local_locationself-location).
+ `cancel` - Causes the flip to cancel halfway through. This can be used to do a half-flip. Default is `False`.

## face_target(self, target=None, ball=False)

Has the bot jump and face `target`, or the ball if `ball` is `True`.

You only need to define `target` or set `ball` to `True`.

+ `target` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `ball` - A boolean.

## boost_down

Faces down (but slightly towards the ball) and boosts.

## ball_recovery(self)

Uses recovery, but has it face the ball instead of a static target.

## recovery(self, target=None)

Orients the bot for a clean landing on the ground or the ceiling, and facing `target`.

+ `target` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector). If not defined, then the bot will simply right itself. Default is `None`.

## brake()

Applies a throttle in the opposite direction of the car's forward velocity.
