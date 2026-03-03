# FUNCTIONAL
> - Generating 2 random letters
> - Taking words as an input
> - Displaying lives counter
> - Adding a bomb with timer
> - Checking words are real/not duplicates
> - Visually indicate player turns
> - Add a play button
> - Allow adding new players
> - Allow lobby creation
> - Create text chat
> - Add themes

# NON-FUNCITONAL
> - Create list of possible letter patterns
> - Store in a JSON and handle per game
> - Create players as objects with a lives attribute, once lives == zero, their state becomes spectator and are removed from player pool
> - Create a gameplay loop which ahs a counting down timer in each loop, loop finishes if timer == zero (thus current user losing life) or valid word submitted
> - Create a word validation function and check from duplicates using a seperate file (perhaps hash table for quick searhcing)
> - Have a global variable for current_player  which switches from turn to turn, maybe each player has a pointer that increments to quickly switch between players.
> - Create player icons, nothing crazy. Perhaps allow customfile uploads under 1mb/ compress to under 1mb.
