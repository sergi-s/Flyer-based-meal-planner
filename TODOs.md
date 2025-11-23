<!-- 1- Write a script weekly that scraps https://flyers.smartcanucks.ca/canada for all flyers of all major stores (Sobyes / costco / walmart ...etc)

2- parse each flyer to extract the information out of it (most importantly what are the current discounts) -->

<!-- 1- https://backflipp.wishabi.com/flipp/items/search?locale=en&postal_code=a1b1w6&q=sobeys -->
products categories 
    1- Meat (beef, pork, poultry, lamb)
    2- seafood (shellfish, fish)
    3- Dairy (milk,  yogurt, cheese)
    4- carbs (rice, pasta, potato)
    5- vegies 
    6- fruits
    7- nuts

<!-- 3- get receipts (too many AIs to choose from) -->

4- save into a db (noSQL) - location of each flyer from which store

5- 
    1- get dietary restrictions / goal from db 
        categories
            1- allergies: egs / soy / sesame / wheat (gluten) / peanuts / tree nuts / fish / shellfish / mustard / sulfites
            2- Other: loactos free / keto / vegan / vegiterian / pescatarian / no pork / gluten free 
            3- not preferences: no prok 
        
        Macros, Calories:
            TBD 

    2- get nearest stores to customer (given the radius)
        1- look at step one 
    3- get discounted items (compare with different stores) 
        1- look at step 2
    4- get recipes
        1- write an algo to exclude pantry items from the recommendation algo
        2- compare total recipe prices 
        3- return cheapest recipes 


        basic algo:
            1- get discounted items per store
            2- get recipes per store
                2.1- Protein,  
                2.2- filter consumer restrictions  
            3- compare recipes 
            4- show top 10

4- make millions