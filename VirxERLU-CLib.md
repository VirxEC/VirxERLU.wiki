# VirxRLCU

## Importing

Do `import virxrlcu`

## parse_slice_for_shot_with_target(do_ground_shot, do_jump_shot, do_double_jump_shot, do_aerial_shot, T, boost_accel, ball_radius, gravity, ball_info, raw_car, targets, safe=1)

Parse slice for one of the specified shots with a target

+ `do_ground_shot` - Either a `1` or a `0`, where `1` represents `True` and `0` represents `False`.
+ `do_jump_shot` - Either a `1` or a `0`, where `1` represents `True` and `0` represents `False`.
+ `do_double_jump_shot` - Either a `1` or a `0`, where `1` represents `True` and `0` represents `False`.
+ `do_aerial_shot` - Either a `1` or a `0`, where `1` represents `True` and `0` represents `False`.
+ `T` - A number, which represents the time remaining.
+ `boost_accel` - A number, which represents the acceleration from boosting. [See `boost_accel` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boost_accel).
+ `ball_radius` - A number, which represents the radius of the ball. [See `ball_radius` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#ball_radius).
+ `gravity` - A tuple of 3 numbers that represents the world gravity. [See `gravity` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#gravity).
+ `ball_info` - A tuple of 2 tuples with 3 numbers each. The first tuple is the ball's location, in the format `(x, y, z)`. The second tuple is the ball's velocity, in the format `(x, y, z)`.
+ `raw_car` - The raw car information. [See `get_raw` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#get_rawself-agent-force_on_groundfalse).
+ `targets` - A tuple of 2 tuples with 3 numbers each. The first tuple is the location of the left-most target in the format `(x, y, z)`. The second tuple is the location of the right-most target in the format `(x, y, z)`.
+ `safe` - Optional. Default `1` (true). Setting to `0` isn't recommended, as the bot might start going for a lot more shots that it can't reach.

Returns an object with the following keys:

+ `found` - If a valid shot was found. Either a `1` or `0`, where `1` represents `True` and `0` represents `False`.
+ `fast` - If the shot is an aerial, this is if the aerial is a fast aerial or not. Either a `1` or `0`, where `1` represents `True` and `0` represents `False`.
+ `shot_type` - `0` for ground shot, `1` for jump shot, `2` for double jump shot, and `3` for aerial shot.
+ `targets` - The left and right targets. It's a tuple of two tuples, each containing 3 numbers in the format `(x, y, z)`.

## parse_slice_for_shot(do_ground_shot, do_jump_shot, do_double_jump_shot, do_aerial_shot, T, boost_accel, ball_radius, gravity, ball_info, raw_car, safe=1)

Parse slice for one of the specified shots

+ `do_ground_shot` - Either a `1` or a `0`, where `1` represents `True` and `0` represents `False`.
+ `do_jump_shot` - Either a `1` or a `0`, where `1` represents `True` and `0` represents `False`.
+ `do_double_jump_shot` - Either a `1` or a `0`, where `1` represents `True` and `0` represents `False`.
+ `do_aerial_shot` - Either a `1` or a `0`, where `1` represents `True` and `0` represents `False`.
+ `T` - A number, which represents the time remaining.
+ `boost_accel` - A number, which represents the acceleration from boosting. [See `boost_accel` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boost_accel).
+ `ball_radius` - A number, which represents the radius of the ball. [See `ball_radius` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#ball_radius).
+ `gravity` - A tuple of 3 numbers that represents the world gravity. [See `gravity` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#gravity).
+ `ball_info` - A tuple of 2 tuples with 3 numbers each. The first tuple is the ball's location, in the format `(x, y, z)`. The second tuple is the ball's velocity, in the format `(x, y, z)`.
+ `raw_car` - The raw car information. [See `get_raw` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#get_rawself-agent-force_on_groundfalse).
+ `safe` - Optional. Default `1` (true). Setting to `0` isn't recommended, as the bot might start going for a lot more shots that it can't reach.

Returns an object with the following keys:

+ `found` - If a valid shot was found. Either a `1` or `0`, where `1` represents `True` and `0` represents `False`.
+ `fast` - If the shot is an aerial, this is if the aerial is a fast aerial or not. Either a `1` or `0`, where `1` represents `True` and `0` represents `False`.
+ `shot_type` - `0` for ground shot, `1` for jump shot, `2` for double jump shot, and `3` for aerial shot.

## find_landing_plane(car_location, car_velocity, gravity_z)

Find the plane (side wall, back wall, ceiling, or floor) that the car will collide with first

+ `car_location` - A tuple of 3 numbers, which represents the location of the car in the format `(x, y, z)`.
+ `car_velocity` - A tuple of 3 numbers, which represents the velocity of the car in the format `(x, y, z)`.
+ `gravity_z` - A number that represents the z value of the world gravity. [See `gravity` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#gravity).

Return a number. `0` and `1` for the side walls, `2` and `3` for the back walls, `4` for the ceiling and `5` for the floor.

## get_jump_time(car_to_target_z, car_z_velocity, gravity_z)

Get the time required to jump and reach the target height

+ `car_to_target_z` - A number that represents how high the target is above the car.
+ `car_z_velocity` - A number that represents the z velocity of the car. [See `velocity` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#velocity).
+ `gravity_z` - A number that represents the z value of the world gravity. [See `gravity` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#gravity).

Returns a number that represents the time, in seconds. If it isn't possible, it simply returns the time to the apex of the jump.

## get_double_jump_time(car_to_target_z, car_z_velocity, gravity_z)

Get the time required to double jump and reach the target height

+ `car_to_target_z` - A number that represents how high the target is above the car.
+ `car_z_velocity` - A number that represents the z velocity of the car. [See `velocity` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#velocity).
+ `gravity_z` - A number that represents the z value of the world gravity. [See `gravity` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#gravity).

Returns a number that represents the time, in seconds. If it isn't possible, it simply returns the time to the apex of the jump.

## time_to_speed(boost_accel, forward_velocity, boost_amount, target_speed)

Get the time required to reach some speed

+ `boost_accel` - A number, which represents the acceleration from boosting. [See `boost_accel` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boost_accel).
+ `forward_velocity` - A number, which represents the forward velocity of the car. [See `local_velocity` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#local_velocityself-velocitynone).
+ `boost_amount` - A number, which represents the amount of boost that the car has. [See `boost` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boost).
+ `target_speed` - A number, which represents the desired target speed.

Returns a number that represents the time, in seconds.

## ground_shot_is_viable(T, boost_accel, raw_car, target_z, direction, distance_remaining)

Check if a ground shot is still viable

+ `T` - A number, which represents the time remaining.
+ `boost_accel` - A number, which represents the acceleration from boosting. [See `boost_accel` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boost_accel).
+ `raw_car` - The raw car information. [See `get_raw` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#get_rawself-agent-force_on_groundfalse).
+ `target_z` - A number, which represents the height of the target ball location.
+ `direction` - A tuple of 3 numbers, which represents the direction from the car to the ball in the format `(x, y, z)`.
+ `distance_remaining` - A number, which represents the distance from the car to the ball.

Returns `True` or `False`.

## jump_shot_is_viable(T, boost_accel, gravity, raw_car, target_z, direction, distance_remaining)

Check if a jump_shot is still viable

+ `T` - A number, which represents the time remaining.
+ `boost_accel` - A number, which represents the acceleration from boosting. [See `boost_accel` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boost_accel).
+ `gravity` - A tuple of 3 numbers that represents the world gravity. [See `gravity` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#gravity).
+ `raw_car` - The raw car information. [See `get_raw` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#get_rawself-agent-force_on_groundfalse).
+ `target_z` - A number, which represents the height of the target ball location.
+ `direction` - A tuple of 3 numbers, which represents the direction from the car to the ball in the format `(x, y, z)`.
+ `distance_remaining` - A number, which represents the distance from the car to the ball.

Returns `True` or `False`.

## double_jump_shot_is_viable(T, boost_accel, gravity, raw_car, target_z, direction, distance_remaining)

Check if a double jump is still viable

+ `T` - A number, which represents the time remaining.
+ `boost_accel` - A number, which represents the acceleration from boosting. [See `boost_accel` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boost_accel).
+ `gravity` - A tuple of 3 numbers that represents the world gravity. [See `gravity` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#gravity).
+ `raw_car` - The raw car information. [See `get_raw` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#get_rawself-agent-force_on_groundfalse).
+ `target_z` - A number, which represents the height of the target ball location.
+ `direction` - A tuple of 3 numbers, which represents the direction from the car to the ball in the format `(x, y, z)`.
+ `distance_remaining` - A number, which represents the distance from the car to the ball.

Returns `True` or `False`.

## aerial_shot_is_viable(T, boost_accel, gravity, raw_car, target)

Check if an aerial is still viable

+ `T` - A number, which represents the time remaining.
+ `boost_accel` - A number, which represents the acceleration from boosting. [See `boost_accel` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#boost_accel).
+ `gravity` - A tuple of 3 numbers that represents the world gravity. [See `gravity` under `VirxERLU` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#gravity).
+ `raw_car` - The raw car information. [See `get_raw` under `car_object` in `util/agent.py`](https://github.com/VirxEC/VirxERLU/wiki/Agent#get_rawself-agent-force_on_groundfalse).
+ `target` - A tuple of 3 numbers, which represents the location of the target in the format `(x, y, z)`.

Returns `True` or `False`.
