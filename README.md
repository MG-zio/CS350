## Work from my time in CS-350 Emerging Sys Arch and Tech at SNHU.
#### Summarize the project and what problem it was solving.

This project used a Raspberry Pi and a temperature and humidity sensing module in a program designed to control a thermostat. The system could be heating, cooling, or off and had a set temperature that could all be controlled using buttons on a breadboard I had connected to the Raspberry Pi. The system used a state machine and moved between states when using one of the buttons. Also connected to the system were lights and an LCD screen which helped the user know what the current temperature was, and whether the system is in a cooling or heating state, and whether the system should be actively heating or cooling to reach the desired temperature.

#### What did you do particularly well?

I think I did my best work in my reflection on the system. I think I did a good job explaining the errors I encountered in my work, and how the system could function without my faulty module. I also documented well how I determined what was wrong in my circumstance which I believe taught me a lot about how the integrated system worked, especially with regards to the IC2 system that was used to connect the temperature and humidity sensor.

#### Where could you improve?

I think one of my major issues with the course was the usage of Ubuntu which I was not familiar with at all before this course. I had to do a lot of troubleshooting throughout the course and learned a lot, but I was unable to properly implement some things in a reasonable amount of time despite my efforts.

#### What tools and/or resources are you adding to your support network?

If I work with another embedded system that uses a raspberry pi, I will look on the forums.raspberrypi.com for help diagnosing and solving problems. Their advice was what informed me about how to attempt to transfer data to the module and to use the IC2detect command to show all the IC2 slots that were connected at that time.

#### What skills from this project will be particularly transferable to other projects and/or course work?

More experience assembling embedded system hardware is something that will be transferable to many small projects I do in the future. I have previously helped family members set up embedded systems to operate things like garages or thermometers, so I expect my experience in this class to be transferable when I take on a task like that again.

#### How did you make this project maintainable, readable, and adaptable?

I made sure to maintain comments that were clear and concise, and I tried to make my code self-explanatory so that it did not need excessive commenting for someone who maintains it to understand it in the future. Many of the features in the state machines were also not fully utilized for the project but would be used if the project continued to be developed. For example, the enter functions for heating and cooling made a light turn on and blink, but it was immediately changed which made it not an obviously useful function. In the future if there were functions to carry out before changing state, these functions would be important and since they are already being called, no major change in the codebase would be needed.
