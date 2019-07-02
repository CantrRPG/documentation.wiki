# Introduction

The announcement about introduction of universal taint was already a few weeks ago and I feel like the initiative has lost its momentum.
How is that possible, that I was consistently against the idea of universal indoor rot until february and then I've changed my mind to decide to both support the idea and take part in designing it?

If you were following my posts from the time when I was more active, e.g. when I was chair of RD, I was emphasising the fact that the problem of overproduction should be reduced mostly by increasing consumption. In short, consumption means using goods owned by the character on a daily basis (or at least frequently).
But let's start with the first question - does the overproduction exist?
I'll list here all the types of continuous consumption in game and relate it to the global production.

Each of these will be presented as a number - how many Days of Work (DoWs) worth are/need to be spent every day for the specific way of consumption. For example, if all domesticated animals eat 1000 grams of hay every day, then, assuming 1 DoW of hay is 500 grams, it's 2 DoWs per day.

# Consumption

The brief list of items, which will be explained in more detail below.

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

### Food for humans - 266 DoWs per day

97048 DoWs were eaten in last 365 days (it is including some non-zero value of meat jerky and honey), it's both for nutrition and healing, as it's impossible to split these because of existence of dual-action foods.

The types eaten most in terms of volume:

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

The types eaten most in terms of value:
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

### Feed for animals - 168 DoWs per day

168 DoWs per day (calculated as hay made from grass, as it's the most effective nad most common)

More specific amount
40372 in packs
34508 as objects
21675 as steeds (vehicles)

### Time-based deterioration and repairs - 147 DoWs per day

To repair as much as deterioration happening every day is 147 DoWs per day.

```
repair_per_day 	number 	name
19.96093750 	1825 	steel_battle_axe
11.06473214 	4957 	iron_shield
8.18812500 	2382 	bone_knife
6.31200000 	3156 	stone_hammer
6.08093750 	1769 	bone_needle
```

### Firework - 24,5 DoWs per day

4403 DoWs were burned in last 180 days (older statistics were affected by a bug)

### Abandoned ships sunk - 10 DoWs per day

28 ships have sunk in last 365 days. It resulted in destruction of 1637.0083 DoWs of raws, 2002 DoWs of objects, not including value of ships.

The most valuable items that have sunk are masts and sails, as you can see here:

```
sum_value 	SUM(number) 	subtype
198.25434784900003 	10 	gaff_mainsail
171.74287028799998 	10 	staysail
171.74287028799998 	10 	jib
162.43866780789998 	11 	mainmast
88.31782199399998 	5 	foremast
54.74999999997 		9 	iron_shield
```

### Vehicle fuel - 3,5 DoWs per day

744771 grams were used mostly being it petrol, which gives 1291 DoWs in 365 Days. It's much less than I've expected and I think it may be the same for you too.

# Production

1205 of about 2500 characters in the game are working right now, which results in 1205 DoWs produced every day. Many of these are sleepers, but I suspect, if it becomes necessary, the number of characters working could increase quickly. It's also not taking into account that skills affect productivity, which is controlled by players, so it could give even +40% productivity if needed.

The worst case for the game (even though profitable for each town individually) are the sleepers who never speak, never eat anything than cheapest food and never consume anything else, but keep producing goods. In short, it's almost impossible to balance the economy with people like that.

# We have the problem

I hope these statistics are enough to show that we do have a problem of overproduction. 1205 DoWs are produced and 619 DoWs are consumed, which results in about 586 DoWs of overproduction every day, which may either be used for permanent structures (but it's less and less important when we have so much)

# Why there will be no easy solution

Ok, but let's assume we found a way for characters to be able to consume more without breaking the game balance. For example, something that makes people consume (at average) two times more than they produce, which is 2410 DoWs of consumption for 1205 DoWs of production. It means the global amount of stored resources decreases every day by 1205 DoWs. Over one thousand DoWs is much, isn't it? But not if it's compared to the already stockpiled resources globally.

What is the global state of stockpiles? Let's see the list of resources in largest quantity (in terms of DoWs, which equals to the cost of production using the most effective method)

```
DoWs			raw 	
128535.6590		iron
107064.5231		wood
80744.5640		salt
70572.2667		propane
65198.9500		gold
45137.2125		water
44517.2900		rubber
42415.3140		steel
```

That's huge. And even though no single resource type became dominant in terms of hoarding, all the resources combined can be added up to about 3 000 000 (three million) DoWs of hoarded resources\*, which usually lie in stockpiles of wealthy towns and are ready to be used in case a new mean of consumption is introduced.

Comparing it with out hard-worked 1205 DoWs of daily decrease, it means we'd need 2490 days to eat it up. And it's all in a very optimistic situation that we are able to create a new mean of active consumption, something that never happened in Cantr history.

* 3000000 is ignoring the value of unprocessed animal raws and honey (as the value of already existing stocks has increased drastically after making production harder)

# The problems and observations

So even if reaching the goal of increasing consumption doesn't solve all the Cantr's problems, there are numerous problems to even come closer and touch the matter:

### it's very hard to introduce new ways to spend wealth without affecting production

Currently there are three main incentives for spending the resources continuously:

 - to furher increase production (fuel for drills and harvesters)
 - to get advantage in combat (healing food, in the past also energy food)
 - to show off - without any profit given by game mechanics (fireworks)

There are also others, like using fueled vehicles or steeds for travel, but in my opinion they are minor compared to these three. For the first one, it's not really increasing consumption, because if you spend 1 DoW of fuel to produce 5 DoWs of coal more, then it means in net gain of +4 DoWs. Of course, it's ignoring the fact that character probably needs to trade/transport this fuel (which is good), but in the long term it leads to further overabundance of everything. The second was traditionally vetoed in RD, even though I think it may be a good direction, especially if it's something that you need spend continuously to be prepared for a fight, not only when the combat has already happened.

### piles created by previous generations

For most of the towns the main way of getting rich was to get resources produced by the townsmen, which were usually producing more than they were consuming (for the common good). It's not that bad if these were active characters, because they might sometimes need some of these goods to get better clothes or build a vehicle. But probably every city in the game had/has a group of voiceless golems, which never said or wanted anything, but cease their sleep only to join another project set up by somebody else. It's also often the case that a lonely traveller dies and the town takes over their belongings. The more extreme situation happens when the last citizen of the neighbouring town dies and then all the stockpiles (with goods produced by their golems and confiscated from dead travellers) are put into one huge stockpile. It's almost impossible to create a system of consumption that tackles these stockpiles but doesn't touch small/young towns which didn't benefit from any of these.

### It's impossible to start the work on means of consumption without reducing these huge piles

I have the largest pile in the game and I still it needs to happen, even though it will mean adjusting the life goals of some of my characters.

### People already leaving the game because of boredom
 - people who left the game because of boredom (survey results)

Exit survey results for last 180 days:

5	Nie mam dość czasu na zajmowanie się moimi postaciami.
9	Sytuacja w realnym świecie się zmieniła, nie mogę poświęcać czasu na grę.
5	Z różnych względów straciłem zainteresowanie grą (podaj szczegóły poniżej)
3	Inna (podaj szczegóły poniżej)

And three of six text comments have directly specified "boredom"

 - responsibility of all players, whether they are active in the community or not

After the survey about universal taint was published in which majority (however slight) has supported the idea of universal rot, I've heard some voices that lower the importance of the votes, specifically the ones which were supportive to the idea. One of the accusations was that these people who were voting "yes" are new players and don't care about the game. There are two problems with that. The first one: I don't know how these people voted, because the results are anonymous, but it's hard to say for sure. The second: there are not enough new players to significantly affect the survey results. Out of 222 votes, only about 20 were submitted by the people who played for less than a real year. And this observation leads to another problem.

### It's hard to attract new players


### Especially when old players don't want it

 - "Let's do something to attract new players." and when something is done then "Do something that will REALLY help attracting new players, don't touch my pile of potatoes"


# What was changed in the idea to make is as good as possible

 - simplified formula, to have it perform well
 - don't allow any ways to keep raws forever by a one-time spending
 - the plan was to make taint rate progressive in respect to pile size, it was easy to avoid
 - flattened formula, so the difference is much smaller
 - my ideas years ago (exeris)

 - promote specialization
 - change of focus from "how much you have" to "how much your community can produce" - promote groups
