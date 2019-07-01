Statistics:

The announcement about introduction of universal taint was already a few weeks ago and I feel like the initiative has lost its momentum.
How is that possible, that I was consistently against the idea of universal indoor rot until february and then I've changed my mind to decide to both support the idea and take part in designing it?

If you were following my posts from the time when I was more active, e.g. when I was chair of RD, I was emphasising the fact that the problem of overproduction should be reduced mostly by increasing consumption. In short, consumption means using goods owned by the character on a daily basis (or at least frequently).
But let's start with the first question - does the overproduction exist?
I'll list here all the types of continuous consumption in game and relate it to the global production.

Each of these will be presented as a number - how many Days of Work (DoWs) worth are/need to be spent every day for the specific way of consumption. For example, if all domesticated animals eat 1000 grams of hay every day, then, assuming 1 DoW of hay is 500 grams, it's 2 DoWs per day.

# Consumption

The brief list of items, which will be explained in more detail tomorrow.

```
DoWs		Thing
147		Repairs
168		Feed for animals
10		Sunk Ships
24,5		Fireworks
3,5		Vehicle fuel
266		Food for humans
```
Summarizing, 619 DoWs are consumed every day

### Time-based deterioration and repairs

To repair as much as deterioration happening every day is 147 DoWs per day.

```
repair_per_day 	number 	name
19.96093750 	1825 	steel_battle_axe
11.06473214 	4957 	iron_shield
8.18812500 	2382 	bone_knife
6.31200000 	3156 	stone_hammer
6.08093750 	1769 	bone_needle
```

### Feed for animals

168 DoWs per day (calculated as hay only)

feed 40372 in packs
34508 as objects
21675 as mounts

### Abandoned ships sunk

10 DoWs per day

28 ships have sunk in 365 days. It resulted in destruction of 1637.0083 DoWs of raws, 2002 DoWs of objects, not including value of ships

The most valuable items that have sunk are masts and sails.

```
sum_value 	SUM(number) 	subtype
198.25434784900003 	10 	gaff_mainsail
171.74287028799998 	10 	staysail
171.74287028799998 	10 	jib
162.43866780789998 	11 	mainmast
88.31782199399998 	5 	foremast
54.74999999997 		9 	iron_shield
```
### Firework

24,5 DoWs per day

4403 DoWs were burned in 180 days (older statistics were affected by a bug)

### Vehicle fuel

3,5 DoWs per day

fuel 744771 grams of mostly petrol - 1291 DoWs per 365 Days 

### Food for humans

266 DoWs per day

food 97048 DoWs in 365 days (but including non-zero value of meat jerky and honey)

```
amount 	subtype 	
14739501 	potatoes
5772910 	carrots
5360893 	rice
2833622 	spinage
2780033 	bread
2098813 	potato chips
1757915 	cooked meat
```

```
DoWs 	subtype
7469.3717 	meat jerky
6052.6727 	honey
3661.4770 	smoked meat
3580.2746 	cooked meat
3392.3558 	grilled meat
3259.8920 	salted meat
3006.8956 	potato chips
2706.9455 	bread
```

# Production

1205 DoWs

1205 of about 2500 characters in the game are working right now. Many of these are sleepers, but I suspect, if it becomes necessary, the number of characters working could increase quickly. It's also not  taking into account that skills affect productivity, which is controlled by players, so it could give even +40% productivity if needed.

# We have the problem



# The problems

 - very hard to introduce new ways to spend time without affecting production
 - piles created by previous generations
 - cannot start the work without getting rid of the highest piles
 - I have the largest pile in the game
 - will require adjusting goals of some characters
 - people who left the game because of boredom (survey results)
 - responsibility of all players, whether they are active in the community or not
 - hard to attract new players
 - "Let's do something to attract new players." and when something is done then "Do something that will really help attracting new players, don't touch my pile of potatoes"

### What was changed to make is as good as possible

 - simplified formula, to have it perform well
 - don't allow any ways to keep raws forever by a one-time spending
 - the plan was to make taint rate progressive in respect to pile size, it was easy to avoid
 - flattened formula, so the difference is much smaller
 - my ideas years ago (exeris)

 - promote specialization
 - change of focus from "how much you have" to "how much your community can produce" - promote groups
