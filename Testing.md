
# Testing

It can be difficult to get a hit.  Using turrets and standing behind enemies has a better chance.  The bad spread from the Turrets means sometimes the merc can get hit.

## Example Layout

![Testing unit layout](./media/Testing%20Spawn%20Example.png)

## Steps
* Create units.  Prefer enemy elites and friendly turrets.
    * These should be all around the merc.  
    * Best bet is being on the very edge of turret scatter as they will try to not fire when merc is inline.
* Set the friendly alliance for the spawns.
* In the log, look for a hit on the merc during the friendlies' turn.

## Commands

`health 10000`

I *think* changing the merc to invisible might help, but not sure.  
`invis`

`smuc anc_elite`

Target must be under cursor.
`set_alliance PlayerAlliance`

To see the units behind.
`wallhack`