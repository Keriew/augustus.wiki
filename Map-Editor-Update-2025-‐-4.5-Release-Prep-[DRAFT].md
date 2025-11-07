# Map Editor 2025 Update Documentation for Mapmakers

## Overview

Key changes:
- Parameter Number has been converted to Formula - more below.
- Custom variable display now supports referencing custom variable value inside the text.
- Area and terrain events use rectangle selections based on opposite corner grid offsets, instead of Grid Offset + Radius.
- Events minimum repeat period is 1 day instead of 1 month.
- Custom variables can be directly updated to be equal to a city property via 'Custom variable change value - city property' action.
- Randomized values can now be generated directly within formulas, replacing MIN - MAX parameters.
- New in-game conditions and actions, including player promotion events.
- Extended map editor tools (custom earthquakes, rubble placement)
- New Empire Icons as an argument in XML empires.

This document explains how to use the new features.

---

## 1. Formula-Based Number System
All numeric fields that previously required fixed integer input now support **formula expressions**.

### Supported Syntax
- Standard arithmetic: `+`, `-`, `*`, `/`
- Parentheses for precedence and order of operations: `( )`
- References to custom variables: `[id]` inserts the current value of variable `id`
- Random number ranges using `{min,max}` notation

### Example Formulas
| Purpose | Previous Input | New Formula Format |
|--------|----------------|-------------------|
| Add a fixed value | `+5` | `+5` |
| Random increase | `MIN 1 MAX 6` | `{1,6}` |
| Dynamic increase based on variable | (Not previously supported) | `[3] * 2` |
| Add random scaled by variable | (Not previously supported) | `{1,6} + [2]` |

### Example

Let's say we'd like to introduce a new custom variable, that will track a number of active Wheat Farms player has.

<img src="https://github.com/user-attachments/assets/a6d1e7a0-748a-4242-a547-591ae779f6f8" width="650"/>

Take note of the ID of the variable, then set up a new event:

1. Set repeat frequency to between 1 and 1 day - this will ensure that the value is updated every in-game day (Please Note: game engine counts 16 days in every month, and the date displayed in the top bar is only a visual. Players will have an experience of the events running every ~2 days.)
2. Add a new action - Change custom variable value - city property.

<img src="https://github.com/user-attachments/assets/1f4c93d7-64af-45f6-a8f6-24d07bde94be" width="650"/>

3. Select the custom variable from the list

<img src="https://github.com/user-attachments/assets/ff6cec78-60b1-4669-ad11-a622beb81a5a" width="650"/>

4. Select the Building Count from City Property list

<img src="https://github.com/user-attachments/assets/a9da9578-f743-46cd-ad88-fb2cf79af9c7" width="650"/>

5. Two new fields will appear urging you to give more details. Depending on which city property you selected, you might have to select up to 3 additional values. Some properties do not require any additional fields.

<img src="https://github.com/user-attachments/assets/0240f28d-f3d0-4a2a-a956-9d88e3222715" width="650"/>

6. In this case, we will select 'Wheat' standing for Wheat Farm, and Active - True, to count only active Wheat Farms. 

<img src="https://github.com/user-attachments/assets/4d157c49-9c47-449d-804c-7f5db178d495" width="650"/>

Now that we have the custom variable being updated every day, let's set up another event to take advantage of the formula system.
Let's set up an event that will pay out randomly 15-20 Dn monthly, multiplied by every active wheat farm, and communicate that information to the player using custom variable display value. 

Head back to custom variables, select Text to display and type `'You have [1] working wheat farms.'`

<img src="https://github.com/user-attachments/assets/6d6f8c12-2773-475f-b0f0-662178010637" width="650"/>

Then, tick the 'Visible' checkbox and select a colour of the label from the list. This is how the label will appear in-game, but [1] will be replaced by the value of Custom Variable ID 1 - in our case, that's Wheat Farms.

<img src="https://github.com/user-attachments/assets/c5a283ff-0579-4829-b78a-23ebe3f57338" width="650"/>

Let's add a second event that will pay out our chosen money to the player.

This time, select 'months' from the dropdown as the repeat frequency. After changing the frequency from days to months, the frequency will automatically convert the timescales, and since 1 day = 1/16 of a month, it will be rounded down to 0, so remember to change that to 1 month.

<img src="https://github.com/user-attachments/assets/7fdd0f32-b8db-49e2-8dc0-a680da4ade26" width="650"/>
<img src="https://github.com/user-attachments/assets/be5cf385-18c7-4182-a1dc-049a55e4bf0c" width="650"/>

Add an action 'Adjust money', and set the formula:

<img src="https://github.com/user-attachments/assets/e81b0bb6-9d40-44c3-8c0d-6d7cde272e0a" width="650"/>

Since we'd like to get a random number between 15 and 20 (so one of 15,16,17,18,19,20), we write `{15,21}`. That's because random generator is `{INCLUSIVE,EXCLUSIVE}`.

Then we'd like to multiply that by the number of farms:

`{15,21}*[1]`.

<img src="https://github.com/user-attachments/assets/4a7f48fc-2d3b-440c-8620-689b996fc61c" width="650"/>

In game, the player will see this:

<img src="https://github.com/user-attachments/assets/f4d205d6-51d8-4940-a485-1873d4a7ce25" width="650"/>
<img src="https://github.com/user-attachments/assets/abcb1a42-f332-4221-915e-d668763ca13e" width="650"/>

And just as first day of the month hits, player gets awarded the money we set up via the event:
(Wages have been set to 0 and all levy-paying buildings were removed to see the amount clearly)

<img src="https://github.com/user-attachments/assets/b547c49e-b6e8-48a0-94c6-fa0b4f2006e2" width="650"/>
<img src="https://github.com/user-attachments/assets/0a25ad6c-1823-43ae-a586-c03d024f0196" width="650"/>

7052-6976 = 76  
76 / 4 = 19  

This month, the event rolled out 19, and paid 19 for every one of 4 farms, netting the player 76 Dn.

---

## 2. Rectangle-Based Area & Terrain Selection

Area/terrain event actions and conditions now use **rectangle selections** instead of radius-based targeting.
This means that clicking either of parameters `Corner 1` or `Corner 2` will launch a land selection tool, which prompts you to select an area for the event:

<img src="https://github.com/user-attachments/assets/0dd2646b-9579-414d-9b0c-edff0b9fd707" width="900"/>
<img src="https://github.com/user-attachments/assets/618fc643-d4c6-4a8c-859d-0538bf4bfa13" width="900"/>
<img src="https://github.com/user-attachments/assets/0c2fbc1f-1ba8-475d-8b50-962dcbe6df8c" width="900"/>

Selected area can be changed, and selected terrains will stay highlighted in the editor with an appropriate tooltip showing which event is associated with this area.
---


## 3. New Conditions, Actions and city properties

Conditions:
- Formula comparison
- Terrain in area
Actions:
- Custom variable value from city property
- God sentiment change
- Population sentiment change
- Instant Victory
- Instant Defeat
- Change player's governor rank
- Change building model data (cost, labourers, desirability)
- Change production rate
City Properties available for custom variable value update:
- Difficulty
- Funds
- Population (general, by housing, by age, by employment)
- Savings
- Yearly financial balance
- Resource stock
- All ratings (Favour, Prosperity, Culture, Peace, Health)
- Service coverage score
- Wages (city/Rome)
- Building count (by type)
- Troop count (player/enemy)
- Global terrain count
- Quota fill (by resource, by city, absolute or %)

---

## 4. City Icons
- Mapmakers can now specify an icon for each city individually. The icons and their icon tags are presented in the table below
e.g. `<city name="Rome" x="772" y="470" trade_route_cost="100" trade_route_type="land" icon="ro_capital">`

<img src="https://github.com/user-attachments/assets/eab7a27d-da1d-4592-ace9-9d991c497a53" width="650"/>

For maps created before this change, or cities where icon isn't specified in xml, icons will be randomly allocated from a pool. 