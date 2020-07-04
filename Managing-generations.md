# Managing Population

## crossoverWithFittest
This function will replace half of each network with neurons from the network that is at position 0 in the generation vector. This will be the one with the greatest fitness as this function also calls sortFittest.

## cullAndReplacePop
Takes a single integer parameter for how many networks to remove and replace. Culls the networks with the lowest fitness. New networks will have random weights.

Takes a single parameter (an integer for how many networks should be replaced)

## sortFittest
This function will sort all the networks within a generation in *descending* order based on their fitness.

## mutateAll
replaces x number of weights with new random weights where x is the integer parameter. 

**NOTE: Parameter should be the number of mutates PER LAYER**