This page is for example database queries, with explanations.
Please add queries that you write to this page for future reference.  
These should be grouped by categories.

## Key performance metrics
### Speaking events within day range:
`SELECT SUM(statistic) FROM `statistics` WHERE type='nr_of_publ_talking_e' AND turn>=6320 AND turn<6350`

## Events
See all public events:
```
SELECT *
FROM `events`
WHERE TYPE =4
LIMIT 0 , 30
```

## Keys and locks
### Get all locks:
```
SELECT *
FROM `objects`
WHERE TYPE =13
```

### Get all keys:
```
SELECT *
FROM `objects`
WHERE TYPE =30
```

### Get key for lock:
```
SELECT *
FROM `objects`
WHERE TYPE =30 AND specifics=<lock id>
```

## Translation
```
Number of translations by translator:
All time:
SELECT SUBSTRING_INDEX(translator,'<',1) as translator, COUNT(translator) FROM `texts` GROUP BY SUBSTRING_INDEX(translator,'<',1) ORDER BY COUNT(translator) DESC
After specific date ordered by last time:
SELECT SUBSTRING_INDEX(translator,'<',1) as translator, COUNT(translator), max(updated) FROM `texts` WHERE updated>='2019-6-01' GROUP BY SUBSTRING_INDEX(translator,'<',1) ORDER BY updated DESC
```

### Top by language:
TODO

## Key performance metrics
### Speaking events within day range:
`SELECT SUM(statistic) FROM `statistics` WHERE type='nr_of_publ_talking_e' AND turn>=6320 AND turn<6350`

## Players
Potential staff (old active players):
```
SELECT *
FROM players
WHERE lastdate > ( 6404 -10 ) &&
STATUS <3
ORDER BY players.register ASC
```

### Players who left
`select id,email,lastdate,register,(lastdate-register) from players where (lastdate-register)>200 AND email!="unknown@unknown.com" and status!=1`

Characters who reached certain age (by days):
`select id,player,lastdate-register from chars where (lastdate-register)>200`

Inactive players of characters who reached certain age, without duplicates, by language:
`SELECT players.firstname,players.id,players.email FROM players LEFT JOIN (SELECT chars.player, chars.lastdate,chars.register FROM chars GROUP BY player) as char_player ON char_player.player=players.id WHERE (char_player.lastdate-char_player.register)>200 AND players.email!="unknown@unknown.com" AND players.status!=1 AND players.language=1`

## Players age
### Current players, age when joined:
`SELECT AVG((2019-age) - ((6469-register)/365)) FROM `players` where status<3 and 6469-lastdate<30 and age>1900 and age<2015 and register < ( 6469 - 30 )`

### Current players, age now:  
`SELECT AVG((2019-age) - ((6469-register)/365)) FROM `players` where status<3 and 6469-lastdate<30 and age>1900 and age<2015 and register < ( 6469 - 30 )`

### All time who stayed:
TODO  
### All time who didn't stay: