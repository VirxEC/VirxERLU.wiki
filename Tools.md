# utils/tools.py

## find_jump_shot(agent, target, cap_=6)

Returns an instance of `jump_shot` ([see `utils/routines.py`](https://github.com/VirxEC/VirxERLU/wiki/Routines#jump_shot)) if it could find one. If not, it will return `None`.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `target` -  A tuple of [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s like `(left, right)`
+ `cap_` - The max number of seconds into the future that the method should go. Default & max is 6.

## find_any_jump_shot(agent, cap_=3)

Returns an instance of `jump_shot` ([see `utils/routines.py`](https://github.com/VirxEC/VirxERLU/wiki/Routines#jump_shot)) if it could find one. If not, it will return `None`.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `cap_` - The max number of seconds into the future that the method should go. Default is 3, max 6.

## find_double_jump(agent, target, cap_=6)

Returns an instance of `double_jump` ([see `utils/routines.py`](https://github.com/VirxEC/VirxERLU/wiki/Routines#double_jump)) if it could find one. If not, it will return `None`.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `target` -  A tuple of [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s like `(left, right)`
+ `cap_` - The max number of seconds into the future that the method should go. Default & max is 6.

## find_any_double_jump(agent, cap_=3)

Returns an instance of `double_jump` ([see `utils/routines.py`](https://github.com/VirxEC/VirxERLU/wiki/Routines#double_jump)) if it could find one. If not, it will return `None`.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `cap_` - The max number of seconds into the future that the method should go. Default is 3, max 6.

## find_aerial(agent, target, cap_=6)

Returns an instance of `Aerial` ([see `utils/routines.py`](https://github.com/VirxEC/VirxERLU/wiki/Routines#aerial)) if it could find one. If not, it will return `None`.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `target` -  A tuple of [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s like `(left, right)`
+ `cap_` - The max number of seconds into the future that the method should go. Default & max is 6.

## find_any_aerial(agent, cap_=3)

Returns an instance of `Aerial` ([see `utils/routines.py`](https://github.com/VirxEC/VirxERLU/wiki/Routines#aerial)) if it could find one. If not, it will return `None`.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `cap_` - The max number of seconds into the future that the method should go. Default is 3, max 6.

## find_shot(agent, target, cap_=6, can_aerial=True, can_double_jump=True, can_jump=True)

Returns an instance of [`jump_shot`](https://github.com/VirxEC/VirxERLU/wiki/Routines#jump_shot), [`double_jump`](https://github.com/VirxEC/VirxERLU/wiki/Routines#double_jump), or [`Aerial`](https://github.com/VirxEC/VirxERLU/wiki/Routines#aerial) if it could find one. If not, it will return `None`.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `target` -  A tuple of [`Vector`](https://github.com/VirxEC/VirxERLU/wiki/Agent#vector)s like `(left, right)`
+ `cap_` - The max number of seconds into the future that the method should go. Default & max is 6.
+ `can_aerial` - Whether or not to returns instances of [`Aerial`](https://github.com/VirxEC/VirxERLU/wiki/Routines#aerial). Default is `True`.
+ `can_double_jump` - Whether or not to returns instances of [`double_jump`](https://github.com/VirxEC/VirxERLU/wiki/Routines#double_jump). Default is `True`.
+ `can_jump` - Whether or not to returns instances of [`jump_shot`](https://github.com/VirxEC/VirxERLU/wiki/Routines#jump_shot). Default is `True`.

## find_any_shot(agent, cap_=3, can_aerial=True, can_double_jump=True, can_jump=True)

Returns an instance of [`jump_shot`](https://github.com/VirxEC/VirxERLU/wiki/Routines#jump_shot), [`double_jump`](https://github.com/VirxEC/VirxERLU/wiki/Routines#double_jump), or [`Aerial`](https://github.com/VirxEC/VirxERLU/wiki/Routines#aerial) if it could find one. If not, it will return `None`.

+ `agent` - An instance of VirxERLU. If you're running this from an instance of VirxERLU, pass in `self`.
+ `cap_` - The max number of seconds into the future that the method should go. Default is 3, max 6.
+ `can_aerial` - Whether or not to returns instances of [`Aerial`](https://github.com/VirxEC/VirxERLU/wiki/Routines#aerial). Default is `True`.
+ `can_double_jump` - Whether or not to returns instances of [`double_jump`](https://github.com/VirxEC/VirxERLU/wiki/Routines#double_jump). Default is `True`.
+ `can_jump` - Whether or not to returns instances of [`jump_shot`](https://github.com/VirxEC/VirxERLU/wiki/Routines#jump_shot). Default is `True`.
