# util/utils.py

## backsolve(target, car, time, gravity)

Returns a [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector) describing the acceleration required for a car to reach a target in a specific amount of time.

+ `target` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `car` - A `car_object`.
+ `time` - The time the car needs to reach the target by.
+ `gravity` - The gravity vector. [See `gravity` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#gravity).

## cap(x, low, high)

Returns `x` but capped between `low` and `high`.

+ `x` - A number.
+ `low` - A number.
+ `high` - A number.

## defaultPD(agent, local_target, upside_down=False)

Alters the agent's controller to face a given target. Works for backwards and forwards driving.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `local_target` - The local location of the target to face. [See `local_location` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#local_locationself-location).
+ `upside_down` - If `True`, then this will have the top of the car face the ground. Only works when airborne.

## defaultThrottle(agent, target_speed)

Alters the agent's controller to accelerate to a given speed using throttle and boost.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `target_speed` - A value between -1400 and 2300.

## in_field(point, radius)

Returns whether or not `point` with a radius of `radius` is in the field or not.

+ `point` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `radius` - A number.

## find_slope(shot_vector, car_to_target)

Returns the slope of the bot's position relative to the shot vector.

10 = The bot is on the axis and the ball is between you and the direction to shoot in.

-10 = The bot is on the wrong side.

1 = The bot is about 45 degrees offcenter.

+ `shot_vector` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `car_to_target` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector) that is the target's location minus the bot's location.

## post_correction(ball_location, left_target, right_target)

Returns target locations that are corrected to account for the ball's radius.

+ `ball_location` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `left_target` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `right_target` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).

## quadratic(a, b, c)

Returns the 2 roots of a quadratic.

+ `a` - A number.
+ `b` - A number.
+ `c` - A number.

## shot_valid(agent, shot, threshold=100, target=None)

Returns whether or not the ball is still where the shot anticipates it to be.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `shot` - An instance of a shot routine. [See `util/routines.py`](https://github.com/VirxEC/VirxERLU/wiki/Routines).
+ `threshold` - A number in unreal units. The higher it is, the more forgiving the function is. Default 100.
+ `target` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector). If undefined, it will default to `shot.ball_location`.

## side(x)

Returns 1 for orange team and -1 for blue team

+ `x` - A team. If you're running this from an instance of VirxERLU, pass in `self.team` (for current team) or `not self.team` (for the enemy team).

## sign(x)

Returns the sign of x - either `-1`, `0`, or `1`. Python doesn't have built-in method to do this like it should, so it's here instead.

+ `x` - A number.

## steerPD(angle, rate)

A Proportional-Derivative control loop used for defaultPD.

+ `angle` - Angle in radians.
+ `rate` - A number.

## lerp(a, b, t)

Returns the linear interpolation from a to b using t.

For instance, when t == 0, a is returned, and when t is 1, b is returned, and when t is 0.5, the midpoint from a to b it returned.

+ `a` - A number or a [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `b` - A number or a [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `t` - A number or a [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).

## invlerp(a, b, v)

Returns the inverse linear interpolation from a to b with value v.

For instance, it returns 0 if v is a, and returns 1 if v is b, and returns 0.5 if v is exactly between a and b

+ `a` - A number or a [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `b` - A number or a [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).
+ `v` - A number or a [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector).

## send_comm(agent, msg)

Sends the object `msg` to the match communication server after attaching the bot's index and team.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `msg` - A Python object.

## peek_generator(generator)

Returns the next value in a generator. If there isn't another value, it will return `None`.

+ `generator` - A Python generator.

## almost_equals(x, y, threshold)

Returns if `x` is equals to `y` within the range of `threshold`.

+ `x` - Some value that supports basic math.
+ `y` - Some value that supports basic math.
+ `threshold` - Some value that supports basic math.

## point_inside_quadrilateral_2d(point, quadrilateral)

Return whether or not a 2d point is inside a 2d quadrilateral

+ `point` - A [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector). The `z` coordinate will be ignored.
+ `quadrilateral` - A tuple of 4 [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s, in either a clockwise or counter-clockwise order. The `z` coordinate on each will be ignored.
