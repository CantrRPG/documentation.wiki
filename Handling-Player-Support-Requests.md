This document describes how to help solve player bugs.

# Moving a vehicle
A boat may be stuck, in which case you can move the boat to a free location in the water.  
Once you have the name of the boat, use this query in the database, replacing 'Boat name' with the name of the boat (with quotation marks):  
`SELECT * FROM `locations` WHERE name='Boat name'`  
On the player info page, click [v] for the character that's in the vehicle. Go to the location page to see where the boat is.  
Then, look at the x and y columns of the row for that boat in the database. Note down these values to make sure they are not forgotten.  
Like graphs in math, x is horizontal and y is vertical. However, 0 starts at the top left. Increasing the number for y moves the boat down visually.  
Change the values as necessary for the boat.  
Use this query to find the ship in the `sailing` table, replacing 1 with the id of the boat:  

SELECT * FROM `sailing` where vessel=1`  

Change the x and y coordinates to be the same as what you changed them to in `locations`
Verify through the character's location map that the boat is in a good location.  

If you have permission to send manual events, you can send the following to the location of the boat if the boat is being moved away from the coast:

- English: "A large wave crashes against the nearby coast. As the water recedes, the boat is carried with it out into the sea."  
- Polish: "Wielka fala rozbija się o pobliskie wybrzeże. Gdy woda się cofa, łódź jest przenoszona do morza."  
- Portuguese: "Uma grande onda bate contra a costa próxima. À medida que a água recua, o barco é levado consigo para o mar."  
- Spanish: "Una gran ola choca contra la costa cercana. A medida que el agua retrocede, el bote se lleva al mar."

Or moving in a specific direction:
- English: "A large wave from the south crashes against the boat, pushing the boat north."
- Portuguese: "Uma grande onda do sul se choca contra o barco, empurrando o barco para o norte."