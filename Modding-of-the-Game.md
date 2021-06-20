# Modding

The mod created for the computer-based learning course was responsible for the external timing of the game, i.e., the start and end of the exercises. When a new game was loaded by the students, the time was automatically unpaused and then paused again when the predefined task end was reached. Meanwhile, the mod collected in-game data about the current state of the game. Each month (in-game), a serialized SaveDataModel was sent to a web interface where players could see the data and use it as a decision-making tool to check the impact of their decisions in the game world, such as machine runtime and region pollution. The web interface was also responsible for calculating a company value that was used to create competition between teams. At the end of each task, students were shown the overall score of all teams.

## Custom branch 'university'

For the purpose of the course, some additional changes had to be made to the game's source code, mainly to enable external timing of the game for use in exercises. These changes are available on another branch via the Steam library. The list of changes includes:

1. No console (disable hotkey)
1. No fast forward, only 1x and pause
1. In class TimeManager, add a non-static Property of type bool named "CanAdvanceTime". If set to true the player can pause or set the game speed to normal (no fast-forwarding) at will. If set to false the speed will be set to paused and the player can no longer un-pause the game
1. No bankrupt or win screen
1. No events 
1. No auctions, except for expansion (AI can expand as well)
1. Add a watermark that is always shown, like when we showed the version number. "For educational purposes only"

It was decided to let the students play at 1x speed as this gives more time for decision-making. Fast forward was disabled to show a continuous, i.e. realistic, time progression. The variable `canAdvanceTime` was set to true when an exercise started and to false when it ended. To prevent problems from occurring when a player went bankrupt, bankruptcy was disabled. However, it still had a negative effect on the company score. Events (e.g., increased building maintenance) and auctions (e.g., deliver product x with quantity y to z) were also disabled to ensure that no team had an advantage and the playing field was balanced.

### How to activate the beta?
1. make sure that "Rise of Industry" is part of your Steam library.
2. right-click on the game (in the list) and select "Properties", go to "Betas" and enter the code 'hildesheimuni' to unlock the beta 'university'. Make sure that the beta 'university' is selected in the dropdown menu. Start the game.
3. when the beta is unlocked, you will see a watermark in the bottom right corner that says "For educational purposes only".

## The mod 'ROIData'

For the calculation of the company score, data is read monthly from the game and packed into a SaveDataModel, which is sent serialized to the web interface. 

- ROIDataMod.cs: every month (in-game) the mod sends a serialized SaveDataModel to the web interface.

The model contains information about the current state of the game. This includes a timestamp, company value, demand coverage, credits, machine runtime, player balance, and average pollution. The following list gives an overview of the classes used to calculate each value:

- CompanyValueCalculator.cs: returns the current company value of the player.
- DemandSatisfactionCalculator.cs: calculates the monthly deviation of the quantity sold from the quantity demanded of all products sold by the player.
- LoanCalculator.cs: calculates whether it is possible for the player to repay his current loans without going bankrupt.
- MachineUptimeCalculator.cs: calculates the average machine uptime for all factories owned by the player.
- PlayerBalanceCalculator.cs: returns the player's current balance.
- PollutionCalculator.cs: provides various functions to evaluate the pollution of the player's regions and his actions to combat it.
- TimeStampCalculator.cs: provides the current date in the game.

### How to activate the mod?
1. go to C:\Programs (x86)\Steam\steamapps\common\RiseOfIndustry\Mods\ (if Steam is installed elsewhere: <Steam path>\steamapps\common\RiseOfIndustry\Mods\.
2. if there is no folder named "Mods", create the "Mods" folder in ...\common\RiseOfIndustry\.
3. put the unzipped folder 'ROIData' in the mods folder (in ROIData there is a folder called 'code' which contains the .dll for the mod).