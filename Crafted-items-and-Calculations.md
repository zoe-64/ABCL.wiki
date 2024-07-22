# Crafted items
Crafted items can manipulate ABCL values by using certain keywords. This feature is very experimental and untested, please report if you find any unexpected behaviours. Keywords can be viewed inside [dictionary.json](https://github.com/zoe-64/ABCL/blob/main/Data/dictionary.json) under "CraftingModifiers"

### Diaper capacity: 
* massive - 3
* big - 2
* large - 1

Note currently it doesn't check if the keyword is on a diaper.

### Mess chance modifiers: (additive) 
* special laxative: 0.8
* laxative - 0.4
* weak laxative - 0.2
* stinkies - 0.4
* messy - 0.2

### Wet chance modifiers: (addative)
* special diuretic - 0.8
* diuretic - 0.4
* weak diuretic - 0.2

### Regression:
* hypnotic - 5
     
### Desperation:
* hypnotic - 5

# Calculations
### Regression 
To clear things up, we are going to refer 'the base' as the start value and 'the modifer' as the increasement of 'Regression.base'. <br>
The base starts at value '0' and increases based on the modifer for each time you have an accident.  <br>
The modifier is calculated based of on what clothes you are wearing, certain clothes make you regress faster.  <br>
What clothes effect regression can be viewed in [dictionary.json](https://github.com/zoe-64/ABCL/blob/main/Data/dictionary.json) under "Items" or "Regex".


