# Functions List:
## Printing info
- `self.print_normal`: Prints general info about the dice (mean and std), and prints a graph-like plot of the pdf of the dice
- `self.print_at_least`: Prints general info about the dice (mean and std), and prints a graph-like plot about the chance to get at least a value
- `self.print_at_most`: Prints general info about the dice (mean and std), and prints a graph-like plot about the chance to get at most a value
- `dice.print_summary`: Prints basic information on a collection of dice
## Basic die info
- `self.at_least`: Returns a dictionary describing the chance to get at least that result
- `self.at_most`: Returns a dictionary describing the chance to get at most that result
- `self.mean`: Returns the mean of the die
- `self.std`: Returns the standard deviation of the die
- `self.max`: Returns the maxiumum value the die can roll
- `self.min`: Returns the minimum value the die can roll
- `self.roll`: Simulates a roll of the die
## Basic dice manipulation
- `self.adv`: Returns a new die, describing rolling the current die n times, and taking the highest result
- `self.dis`: Returns a new die, describing rolling the current die n times, and taking the lowest result
- `self.exp`: Simulates exploding a die, i.e., rolling the die, and if it rolls the highest value, roll it again
- `self.count_attempts` : Simulates rerolling a die and counting how many times we need to roll to get a non-zero value
- `self.round`: Rounds the die result
- `self.floor`: Rounds down the die result
- `self.ceil`: Rounds up the die result
- `self.reroll_on`: Simulates rolling a die, and rerolling the dice if the value is in match_list
- `self.reroll_comp`: Rerolls the <self> die based on a comparison condition
- `dice.highest`: Returns a new die, describing taking the highest value of the given dice and values
- `dice.lowest`: Returns a new die, describing taking the lowest value of the given dice and values
## Dice Arithmetic
- `self.__add__`: Creates a die describing the sum of two dice
- `self.__sub__`: Creates a die describing the difference of two dice
- `self.__mul__`: Creates a die describing the product of two dice
- `self.__truediv__`: Creates a die describing the floating point division of two dice
- `self.__floordiv__`: Creates a die describing the integer division of two dice
- `self.__mod__`: Creates a die describing the modulus of two dice
- `self.__pow__`: Creates a die describing rolling the same die multiple times and taking the sum
- `self.__neg__`: Flips the sign of the values of the dice
## Boolean Logic
- `self.__lt__`: Creates a boolean die (can roll 0 [false] or 1 [true]). The new die describes if <self> is less than <other>
- `self.__le__`: Creates a boolean die (can roll 0 [false] or 1 [true]). The new die describes if <self> is less than or equal to <other>
- `self.__eq__`: Creates a boolean die (can roll 0 [false] or 1 [true]). The new die describes if <self> is equal to <other>
- `self.__ne__`: Creates a boolean die (can roll 0 [false] or 1 [true]). The new die describes if <self> is not equal to <other>
- `self.__gt__`: Creates a boolean die (can roll 0 [false] or 1 [true]). The new die describes if <self> is greater than <other>
- `self.__ge__`: Creates a boolean die (can roll 0 [false] or 1 [true]). The new die describes if <self> is greater than or equal to <other>
- `self.__and__`: Creates a boolean die, describing the 'and' operation on two dice
- `self.__or__`: Creates a boolean die, describing the 'or' operation on two dice
- `self.__xor__`: Creates a boolean die, describing the 'xor' operation on two dice
- `self.__invert__`: Creates a boolean die, describing the inversion operator on a die
## Advanced dice manipulation
- `self.count`: Simulates rolling a die, and checking if it appears in the list. The value is based on the amount of times the roll appears in the list
- `self.cond`: Uses the first boolean die to choose a second die
- `self.switch`: Uses the first die (which rolls integers between 0 and N-1) to choose a second die
- `self.dictionary`: Transforms the die according to a dictionary
- `self.get_pos`: Simulates rolling the <self> die <num_dice> times, and taking the <pos_index>th largest value
- `self.drop_pos`: Simulates rolling the <self> die <num_dice> times, and dropping the <pos_index>th largest value
- `self.func`: Executes a generic, 1 argument function, on the <self> die
- `self.reroll_func`: A general reroll function. Simulates rolling a die, and rerolling the dice if a certain condition is met- `dice.get_pos`: Simulates the result of rolling multiple dice, sorting them, taking values after the sorting, and summing the dice
- `dice.drop_pos`: Simulates the result of rolling multiple dice, sorting them, removing values after the sorting, and summing the dice
- `dice.func`: Executes a generic function on dice
- `dice.chain_compare`: Perform a chain comparison of dice
- `dice.count`: Simulates rolling a collection of dice, and checking if it appears in the list.
## Dice Constructors
- `dice.d`: Constructs a new die, which is uniformly distributed over 1 .. size
- `dice.standard_dice`: A helpful function that generates the 7 basic RPG dice. Use: d4, d6, d8, d10, d12, d20, d100 = dice.standard_dice()
- `dice.from_const`: Constructs a trivial die with only one value
- `dice.zero`: Constructs a trivial die with only value of 0
- `dice.list2dice`: Constructs a new die according to a list, such that the chance to get each value in the list is equiprobable
- `dice.range2dice`: Creates a die with the possible results of 0 .. N-1 with probability according to the input
- `dice.binary`: Creates a die with results of 0 or 1
## Plotting
- ~~`dice.plot`: Plots the statistics of a list of dice~~
- ~~`dice.plott`: Plots the basic information of a list of dice~~
- `dice.plot_var`: Plots the mean of a list of dice that depends on variables