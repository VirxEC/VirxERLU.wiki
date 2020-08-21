# util/routines.py

## ceiling_shot

Not practical during competitive gameplay.

## Aerial

Double jumps then boosts up into the air on a flight path towards the ball.

Can hit the ball above 300uus.

Uses a lot of boost. Depending on the situation, it can hit the ball very hard. Fairly accurate, but it might hit the ball a little higher than expected.

## double_jump

Uses both the initial jump and the dodge to gain height, then hits the ball.

Can hit the ball when it's between 250uus and 551uus.

Uses a modest amount of boost, but boost isn't required. When available, it will use it to get to the ball faster and hit it harder. Can't hit the ball very hard. Isn't very accurate.

## jump_shot

Uses the initial jump to gain height (if needed) then uses it's dodge to hit the ball with power in a certain direction.

Can hit the ball from the ground up to 300uus, and can hit the ball while driving backwards.

Uses a modest amount of boost, but boost isn't required. When available, it will use it to get to the ball faster. Will hit the ball very hard, if given the opportunity. Extremely accurate, when given enough time.

## short_shot

Uses flips, boost and throttle to driving at the ball and hit it. Estimates a intercept location on it's own, and it will climb walls to reach the ball.

It can only hit the ball when it's very close to the ground.

Uses a modest amount of boost, but boost isn't required. When available, it will use it to get to the ball faster. Will hit the ball semi-hard if it's lucky. If it's on the right side of the ball, it's kind of accurate.

## atba

Uses flips, boost and throttle to driving at the ball and hit it.

It can only hit the ball when it's very close to the ground.

Uses a modest amount of boost, but boost isn't required. When available, it will use it to get to the ball faster. Will hit the ball semi-hard if it's lucky. Doesn't consider where it's hitting the ball.

## goto

Goes towards a given location.

## retreat

Brings the bot back to it's goal. If there's more than 1 bot on it's team, it will compensate.

## shadow

If used in the offensive zone, it puts the bot in the ideal position to put the ball into the goal.

If used in the defensive zone, it puts the bot in the ideal position to prevent the ball from going into the goal.

## goto_boost

Uses `goto`'s pathfinding, but has a few extra triggers related to boost pads.

## generic_kickoff

Drives at the ball with a full throttle while boosting. Flips into it when it gets close.

## wave_dash

Does a wave dash forwards.

## flip

Flips towards a localized location.

## face_target

Has the bot jump and face a given target, or the ball.

## ball_recovery

Uses recovery, but has it face the ball instead of a static target.

## recovery

Orients the bot for a clean landing on the ground or the ceiling

## brake

Applies the brakes to slow down the car.
