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

- **CompanyValueCalculator.cs**: returns the current company value of the player.
- **DemandSatisfactionCalculator.cs**: calculates the monthly deviation of the quantity sold from the quantity demanded of all products sold by the player.
- **LoanCalculator.cs**: calculates whether it is possible for the player to repay his current loans without going bankrupt.
- **MachineUptimeCalculator.cs**: calculates the average machine uptime for all factories owned by the player.
- **PlayerBalanceCalculator.cs**: returns the player's current balance.
- **PollutionCalculator.cs**: provides various functions to evaluate the pollution of the player's regions and his actions to combat it.
- **TimeStampCalculator.cs**: provides the current date in the game.

### How to activate the mod?
1. go to C:\Programs (x86)\Steam\steamapps\common\RiseOfIndustry\Mods\ (if Steam is installed elsewhere: [Steam path]\steamapps\common\RiseOfIndustry\Mods\.
2. if there is no folder named "Mods", create the "Mods" folder in ...\common\RiseOfIndustry\.
3. put the unzipped folder 'ROIData' in the mods folder (in ROIData there is a folder called 'code' which contains the .dll for the mod).

## The scenarios

As part of the course, students were given five exercises to complete. In each exercise, students had the task of setting up production for a new product. In addition to setting up and maintaining the supply chain, students were given additional exercises to facilitate the achievement of the intended learning outcomes of the course, specifically to gain new skills and build on existing ones. The following list provides an overview of the saves created for the course. It should be noted that some of them are versioned as A and B. This is because students had to choose between importing raw materials/resources from the state or buying a new region to gain the resources themselves. Since students were given a new score for each exercise, two branches of scores were created, those with and those without an import decision. 

- **Exercise 1, Scenario 1**: The first exercise was intended as an introductory exercise where students had to set up production for potatoes and deliver them to the local farmers market. This exercise was not considered for calculating the company score.
- **Exercise 2, Scenario 3**: In the second exercise, students had the task of setting up production for wooden trains and selling them to the toy store. They were given a solution from the previous exercise as a basis. In addition to setting up the supply chain, students had to calculate the bill of materials for the wooden trains, write down the number of buildings needed, calculate the investment costs, and come up with goals and strategies for their fictitious company.
- **Exercise 3, Scenario 5**: Using the profits from the wooden trains, students were asked to make marbles, another product sold in the toy store. In addition to determining the bill of materials, students calculated the time-to-market. The calculation was disclosed in the group reports.
- **Exercise 4, Scenario 7**: Having already produced two products for the toy store, another product, the toy train set, needed to be produced. Since the player region did not contain the necessary iron ore, the students had to consider whether to import the raw material or buy a new region where they could mine it. In addition, since the toy train set consisted of the previously sold wooden trains, students could decide whether they would use all or part of the existing production or build a new production. Since this task could be quite expensive, students were also asked to think about the possibility of borrowing money, which they had to evaluate by calculating the payback period for the production of the toy train set.
- **Exercise 5, Scenario 11**: In the final task, students briefly switched industries to sell two products of their choice to the hardware store. This exercise was particularly influenced by the previous Import Decision exercise. Therefore, two versions A and B of the save state exist.

