Page for example database queries, with explanations  

See all public events:

SELECT *
FROM `events`
WHERE TYPE =4
LIMIT 0 , 30

Get all notes for a character:

Error::throwRedirectTag("char.inventory", "error_max_number_of_object");

Get all locks:
SELECT *
FROM `objects`
WHERE TYPE =13

Get all keys:
SELECT *
FROM `objects`
WHERE TYPE =30

Get key for lock:
SELECT *
FROM `objects`
WHERE TYPE =30 AND specifics=<lock id>

Translation:
Number of translations by translator:
All time:
SELECT SUBSTRING_INDEX(translator,'<',1) as translator, COUNT(translator) FROM `texts` GROUP BY SUBSTRING_INDEX(translator,'<',1) ORDER BY COUNT(translator) DESC
After specific date ordered by last time:
SELECT SUBSTRING_INDEX(translator,'<',1) as translator, COUNT(translator), max(updated) FROM `texts` WHERE updated>='2019-6-01' GROUP BY SUBSTRING_INDEX(translator,'<',1) ORDER BY updated DESC

Top by language:

Speaking events within day range:
SELECT SUM(statistic) FROM `statistics` WHERE type='nr_of_publ_talking_e' AND turn>=6320 AND turn<6350

Potential staff (old active players):
SELECT *
FROM players
WHERE lastdate > ( 6404 -10 ) &&
STATUS <3
ORDER BY players.register ASC

Current players, age when joined:
SELECT AVG((2019-age) - ((6469-register)/365)) FROM `players` where status<3 and 6469-lastdate<30 and age>1900 and age<2015 and register < ( 6469 - 30 )

Current players, age now:
SELECT AVG((2019-age) - ((6469-register)/365)) FROM `players` where status<3 and 6469-lastdate<30 and age>1900 and age<2015 and register < ( 6469 - 30 )

All time who stayed:

All time who didn't stay: