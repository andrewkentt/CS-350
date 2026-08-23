# CS 350 Emerging Systems Architectures and Technologies

## Portfolio Artifacts

For this portfolio, I selected my **Milestone 3 Morse Code State Machine** and my **Final Thermostat Project**. Milestone 3 used a Raspberry Pi, two LEDs, a button, and an LCD to send Morse code messages and switch between SOS and OK. The final project built on many of those same concepts to create a smart thermostat prototype that monitored temperature, allowed the user to change the set point and operating mode, and displayed information through LEDs, an LCD, and UART communication.

## Reflection

**Summarize the project and what problem it was solving.**
The final project was designed to simulate a smart thermostat using a Raspberry Pi. It read the current temperature, compared it to a set temperature, and used different states for heating, cooling, and off. Milestone 3 focused more specifically on using a state machine to control hardware and send Morse code using red and blue LEDs.

**What did you do particularly well?**
I think I did well with troubleshooting and getting the different parts of the projects to work together. There were several times when I had to determine whether a problem was coming from my code, wiring, or hardware. By the final project, I was much more comfortable working through those issues than I was at the beginning of the course.

**Where could you improve?**
I could improve by spending more time planning the program before I start coding. I sometimes spent more time debugging because I would begin making changes before completely understanding where the problem was coming from. Creating a clearer plan first would probably make that process more efficient.

**What tools and/or resources are you adding to your support network?**
This course gave me more experience using Raspberry Pi hardware, Python, GPIO, I2C, UART, state machines, and hardware documentation. I also became more comfortable using error messages, course resources, and documentation to figure out problems instead of expecting to know the solution immediately.

**What skills from this project will be particularly transferable to other projects and/or course work?**
The biggest skills I can take into other projects are troubleshooting, breaking larger problems into smaller pieces, and working with both software and hardware at the same time. I also gained more experience with state machines and event-driven programming, which can be useful in other types of software development.

**How did you make this project maintainable, readable, and adaptable?**
I tried to keep the code organized by separating different responsibilities into classes and methods and using descriptive names and comments. The programs also separated things like display control, state changes, button input, and other hardware functions. This makes the code easier to understand and would make it easier to change or add functionality later.
