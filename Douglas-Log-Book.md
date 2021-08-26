# Week 1 
## Day 1 (16 Aug)
Established that the deliverable should be an improvement/extension of the initial prototype created by the Nursing students.

Every specification should link to a requirement
Every requirement should link to a specification

Things to do
- most effective way to dry a syringe (centrifugal forces, fan, temperature, humidity, etc)
- design concept

1st Design Concept
- Implementing a lifting tray system, to remove the syringes from the basin after washing
- This will free up space in the basin, for the next batch of syringes to be washed, while the previous batch is drying
- Making use of servo motors to make a lifting mechanism
- Syringes will lay flat in the basin, will not need to arrange nicely
![](https://cdn.discordapp.com/attachments/705761180643229699/876875548515766322/image0.jpg)`


2nd Design Concept
- Implement a tray(?) to slot the syringes in
- Tray will pivot on edge of the basin 
![](https://cdn.discordapp.com/attachments/705761180643229699/876875869543608350/image0.jpg)

### Research conducted
- What is the most effective way to dry a syringe? (Placement of syringes, fan, temperature)

Based on research on drying clothing, between using heat or wind to dry clothes, the wind is a better medium. But for optimal performance (fastest drying rate), the use of both will be ideal.

- For vertical placement of syringes
>Pros
>>- Can make use of gravity to allow water droplets or particles to 'slide' off the syringes
>>- Allow for more even drying rates between all syringes, depending on the placement of drying mechanisms

>Cons
>>- Support is required to keep/hold the syringe upright, will reduce overall maximum capacity(maybe)

- For horizontal placement of syringes
>Pros
>>- Larger maximum capacity, as syringes can be stacked on each other during the drying process

>Cons
>>- Syringes may not be evenly dried due to stacking, depending on the placement of drying mechanisms
>>- Longer drying time as water might stagnate inside the syringes due to horizontal positioning

- Differences between drying items with heat or wind
>Based on a scenario where items are dried solely using wind, or solely using heat.
>> Water molecules have to absorb the thermal energy provided to begin to move, once they get enough energy, they will detach and go into the atmosphere as water vapour.
>> For wind, the energy provided to move the molecules is provided by the displacement of air to the wind, which will be faster than heat.
>> For optimum drying rate, both heat and wind can be used in conjunction to dry the syringes at a high rate than if either method was used alone.



## Day 2 (17 Aug)

A meeting was done to discuss design concepts and to present research done on certain topics.

Topics are: 
1. Methods of killing bacteria
2. Efficiency of washing syringes
3. Efficiency of drying syringes (the one I did in Day 1)
4. Researching current constraints at the nursing home
5. Smart Features to implement

Concepts developed by everyone was showcased and then the discussion was had to choose the concept that would be more viable. 
5 Concepts were delivered, and 2 were chosen to propose to Professors during the consultation the next day.

A Gantt Chart was created to plan and track project progress.


## Day 3 (18 Aug)

Performed Quality Function Deployment to find out the needs of the target audience, what which specifications mattered more.

Came to the conclusion of 4 main specifications to meet for our concept
> 1 hour or less to dry 25 syringes

> 30mins or less to wash 25 syringes

> Must be safe for the user, when the user has contact with syringes, the temperature must be below 48 degrees

> Sterilisation can be conducted at a temperature of 65 degrees and above

## Day 4 (19 Aug)

Came to the decision to only use the Raspberry Pi in the concept, as all functions determined in the QFD can be accomplished using the Raspberry Pi. This will save costs as there is no need to run 2 microcontrollers concurrently.

Due to updated information obtained from Q&A by nurses, the team updated QFD and subsequently the concept one final time to emphasize on cleaning separately, with syringes in their own separate 'compartments'

## Day 5 (20 Aug)

Market research was conducted on products in this segment.



## Day 6 (21 Aug)

Headed down to Sim Lim Tower to procure components needed for the project

Components obtained:
> 12V Relay

> 12V, 5A AC to DC Power supply

> DC barrel jack adapter

> Water fittings for 10mm rubber hose

## Day 7 (22 Aug)

Started testing water pump and hose to confirm the viability of the concept.

The first test was done by powering up the pump with a 9v battery to ensure it was functional, and to test the flow rate of the pump.
![](https://cdn.discordapp.com/attachments/880292431545925712/880292909138731079/Screenshot2.jpg)

Next, to check the feasibility of the concept, an attempt was made to create slits in the hoses to mimic the concept but did not have the required precise tools at home needed to perform this action. Hence, decided to use a soldering iron to create holes in the hose to perform the same function as our concept. 

The next test was done by connecting up the fittings and hoses to the water pump and powering the pump with a 9v battery to see the results.
![](https://cdn.discordapp.com/attachments/880292431545925712/880292535409459270/20210822_164252.jpg)

Came to the conclusion that a stronger pump would be required if we were to wash 6 syringes at once, but for the hard prototype, this would be sufficient.


# Week 2
## Day 8 (23 Aug) 

Started working on circuit schematic for the electronic components.