# Reflective Journal
### Jad Nami
This is the complete Reflective Journal for this CART253 semester. 

The journal entries for the final project are found at the bottom of the page.

## September 13, 2026

Starting to learn Markdown and GitHub was a little confusing at first, especially because the words and instructions sometimes seemed more complicated than what was actually being asked of me. However, once I started working with it, I found it much easier to get the hang of. I’m honestly surprised by how fun and cool this process has been. It makes me feel like I’m actually becoming a coder, which is something I didn’t expect to enjoy as much as I do. The language itself can be difficult to understand at first, but once I see how everything connects, it becomes much easier to work with. For my website, I want visitors to find it memorable, whether that is because of its simplicity, its aesthetics, or eventually the work I put into it. I want the website to feel like something that represents my progress throughout the semester rather than just a place to submit assignments. By the end of the course, I hope to have a website that I can look back on often and remember as the place where I achieved a completely new skill. It will be cool to see how much I’ve learned and how my creative coding work develops over time.

![alt text](image.png)


## September 22, 2026 — Instructions Prototypes

For this assignment, I made three small prototypes using basic p5.js drawing instructions. I found the actual process of making them pretty fun, especially because I could quickly change shapes, colours, sizes, and positions and immediately see the result. I liked that even with simple instructions like ellipse(), rect(), and fill(), I could make something that actually looked like a little finished image.

My three prototypes were a sunset, an abstract composition made from circles, and an alien character. I liked making the abstract circles the most because there was less of a specific thing I had to draw, so I could just experiment with the colours and sizes. The final results are a bit limited because I am still learning p5.js, but I think they turned out cute and I can already see how I could make much more complicated things with more instructions.

The most frustrating part of the assignment was honestly everything around the coding. Organizing the folders, making sure the files were in the right place, downloading and copying the templates, and figuring out why something would work locally but not show up correctly on the live website was more annoying than the actual coding. Having to reorganize folders and fix the live site was especially confusing.

Overall, though, I am happy with how everything turned out. I am starting to understand how individual p5.js instructions can be combined to create something more interesting.

![alt text](image-1.png)


## September 30, 2026 — Prototyping Variables

Working on these three prototypes surprised me because I realized how much can be expressed through variables. Before this assignment, I thought coding might be somewhat limiting compared to other creative tools I am used to. I expected that I would have to work within strict rules and that it would be difficult to create anything visually interesting. After experimenting with variables, I actually feel the opposite.

For the growing flower, I used variables to control its size, movement, and colour as it developed over time. For the ocean prototype, I experimented with the sun, moon, sky, and waves, using variables to create movement and changes that represented the transition from day to night. For the balloon, I used variables to control its position and size, making it float and sway naturally.

What I found most interesting was that one variable could affect multiple parts of an image. Using math and functions like sin() also allowed me to create movement that felt less static and more alive. I started to see code less as a set of limitations and more as another creative medium.

I still have a lot to learn, but this assignment made me realize that there are many things I can express with code that I could not express before. It made creative coding feel much more open-ended than I originally expected.

![alt text](ocean-sunset.png)


## October 4th, 2026 — Prototyping Conditionals

For this assignment, I explored different ways conditionals can create behaviour and personality in simple interactive systems. I wanted each prototype to use conditionals in a different way rather than just repeating the same idea.

My first prototype, “Shy Circle,” uses the mouse position to determine how the circle behaves. When the mouse gets close, the circle moves away. I liked this idea because a very simple conditional can make an object feel like it has a personality. It almost feels like the circle is aware of the user and does not want to be approached.

My second prototype, “Lucky Circle,” explores randomness and rarity. Most of the time, the circle stays small and red, but occasionally it becomes large, changes colour, and moves to a random location. The conditional creates a rare event that the user has to wait for. I found this interesting because the interaction does not always produce the same result.

My third prototype, “Split Personalities,” uses the mouse position as a choice. When the mouse is on one side of the canvas, the circle becomes small and green, while on the other side it becomes large and blue. This made me think about conditionals as a way of creating different states or personalities within the same object.

Overall, I learned that conditionals can do more than simply tell a program what to do. They can create choices, reactions, surprises, and different behaviours. Even with very simple code, changing the conditions can make an interaction feel much more alive.

![alt text](shy.png)


## October 17th, 2026 - Prototyping Events

For this assignment, I created three small prototypes to explore how events can change the way a program behaves. Each prototype uses a different type of input to make the program feel interactive.

My first prototype, **Button Addict**, uses mouse clicks. Every time the user clicks, the circle grows larger. I used a variable to store the circle's size and increased it with the `mousePressed()` function. I liked how such a simple interaction could make the program feel responsive.

My second prototype, **Keyboard Orchestra**, explores keyboard input. Pressing different keys changes the circle's colour. I used the `keyPressed()` function and conditional statements to check which key was pressed. This showed me how users can control a program in different ways through simple actions.

My third prototype, **Don't Leave Me**, explores browser events. The program changes its message and background colour when the user switches tabs and returns. I used the browser's visibility event to make the sketch react to the user's behaviour, rather than only responding to mouse or keyboard input.

Overall, these prototypes helped me understand that events allow programs to respond to things happening both inside and outside the canvas. They can make a program feel playful, expressive, or even as if it has a personality. I also learned that a small amount of code can create an interaction that communicates an idea.

If I were to develop these projects further, I would experiment with smoother transitions, additional reactions, and more ways for the user to interact with each sketch.

![alt text](addict.png)
![alt text](orchestra.png)
![alt text](leave.png)

## October 28th, 2026 - Prototyping Functions

For this assignment, I created three prototypes to explore how functions can make code more organized and reusable.

My first prototype, Circle Factory, creates 20 circles with random positions, sizes, and colours. I used a function called createCircle() to generate the data for each circle and return it as an object. I also created a separate function to draw each circle. What I found interesting was how one function could generate many different circles without having to manually define each one.

My second prototype, Traffic Party, explores how functions can give multiple objects the same behaviour. Each circle moves across the canvas at its own speed. Instead of writing separate movement code for every circle, I used one function that receives a circle as a parameter. This helped me understand how functions make it easier to manage many elements that behave similarly.

My third prototype, Shape Chameleon, uses one function to draw different shapes depending on the parameters it receives. By changing the position, size, shape type, and colour, I could create several different objects without repeating the drawing code. This showed me how functions can make a program more flexible.

Overall, I learned that functions are useful not only for organizing code but also for making projects easier to expand. I was surprised by how much variety could come from reusing a small amount of code. The most challenging part was understanding how parameters and return values work together, but experimenting with the three prototypes helped make the concepts clearer.

If I developed these projects further, I would add more interactions and experiment with generating more complex patterns. I hope someone viewing my work can see how simple functions can create a variety of visual results.

![alt text](shapes.png)

## November 6th, 2026 - Prototyping Arrays

Working on these three prototypes helped me understand how arrays allow us to manage multiple elements within a single program. Before this assignment, I mostly worked with individual objects and variables. Using arrays made it possible to create systems where many elements could exist and behave independently.

For my first prototype, **Bubble Universe**, I created an array of bubble objects. Each bubble has its own position, size, speed and colour. Using a loop, I was able to move and draw all the bubbles without having to write separate instructions for each one. I found this particularly interesting because adding more bubbles only required changing one number.

For my second prototype, **Word Salad**, I experimented with an array of strings. I used a collection of words and displayed them at randomized positions, sizes and colours. I enjoyed seeing how something as simple as an array of words could create an unpredictable visual composition.

Finally, **Solar System** explored arrays of objects with more complex properties. Each planet has its own orbital distance, size, speed, angle and colour. Using a loop, I could update each planet's position independently while keeping the code organized.

What surprised me most was how much could be achieved with relatively little code. I am beginning to understand how arrays and loops work together to create more complex systems. I also found it interesting that the same basic concept could be applied to such different projects.

I would be interested in developing these ideas further, particularly by adding interaction and allowing elements to respond to the user's actions. Overall, this assignment helped me understand how arrays make programs more flexible, organized and capable of handling many elements at once.

![alt text](bubbleverse.png)
![alt text](<word salad.png>)
![alt text](<solar system.png>)

# Final Project: Reflective Journal

## Final Project Week 1 — Conceptualization 

When I first started thinking about my final project for CART 253, I had a few different directions in mind. One of my original ideas was to create a small retro racing game, inspired by older arcade racing games where the player sees their car from behind and tries to navigate the road. I liked the idea because it was something I would genuinely enjoy making, especially since I've always been interested in games. I also thought it could be a fun way to bring together different programming concepts from the course.

At the same time, I started exploring another idea: I love plants, so I thought an interactive garden could be cool. The concept was fairly simple at first. I imagined a small tropical environment where someone could plant flowers, watch them grow, and gradually create their own little landscape. I liked the idea of having something that felt peaceful and playful, while still giving the player the freedom to experiment and make their own choices.

As I thought more about both concepts, I started considering which one would give me more opportunities to explore what we had learned throughout the semester. The racing game was exciting, but I felt that the garden could offer a wider range of possibilities. It could involve arrays and objects to manage individual flowers, randomization to give each flower different characteristics, functions to organize the different elements, and loops and conditionals to control how the environment changes. It also offered opportunities to explore animation, interaction, and time-based programming.

That was ultimately what convinced me to move forward with the garden. I didn't want to create something that only looked good or demonstrated one particular programming technique. I wanted to build a project where several different concepts could work together to create a complete experience.

I began imagining what this environment could look like. I wanted a lush tropical setting, with a darker nighttime atmosphere and flowers that would stand out against the landscape. I also liked the idea that the environment wouldn't remain completely static. The passage of time could affect the sky, the lighting, and eventually the flowers themselves. Even though I hadn't started coding yet, I was already thinking about how these different elements could interact.

Another thing I wanted to preserve was simplicity. I didn't want the project to become overly complicated or turn into a traditional game with objectives, scores, or levels. I wanted the player to have a space where they could simply plant flowers and experiment with their own compositions. The experience would be more about creating something than trying to win.

Looking back, this first stage was mostly about figuring out what I actually wanted to make and why. I was moving away from an idea that was more familiar to me and choosing something that could challenge me in different ways. I also realized that a relatively simple concept could become quite interesting through programming. A garden might seem like a straightforward idea, but giving every flower its own characteristics and making the environment respond to time and interaction could create a lot of depth.

I decided to call the project **PARADISE**. At this point, it was still just an idea, but I had a clearer direction and a better understanding of what I wanted to explore through the project.

No screenshot available for week 1 as project was still in very early stages and no code was written yet.

## Final Project Week 2 — Early Development

After deciding on the garden concept, I started working on the actual project in p5.js. This was the stage where I had to take the ideas I had been imagining and figure out how to translate them into code. I wanted to start with the basic environment first, rather than immediately trying to build every feature I had planned.

I began by setting up the canvas and establishing the visual foundation of the garden. I experimented with the placement of the ground, hills, and other landscape elements to create a simple tropical setting. I wanted the environment to have enough visual identity to establish the atmosphere, but I also didn't want the background to take attention away from the flowers. This became an important design decision that I carried throughout the project.

Once I had a basic environment, I started focusing on the flowers. Since planting flowers was going to be the main interaction, I needed a way to create and manage multiple flowers without having to write separate drawing instructions for every single one. This was where arrays and objects became especially useful. I could store information about individual flowers in objects and keep those objects together in an array. Each flower could have its own position and characteristics, while still being managed by the same system.

I also started working with functions and parameters to make the code more organized. Instead of putting all the drawing instructions in one place, I could separate different responsibilities into functions. For example, I could have a function responsible for drawing a flower, while passing it the information needed to determine its appearance and position. This made it easier to reuse the same structure for many different flowers.

Randomization quickly became one of the most interesting parts of the project. I didn't want every flower to look identical, so I started experimenting with random values for things like colour, size, and petal count. I also wanted flowers to have slightly different behaviour, so I explored giving them individual growth speeds and movement. This meant that even though all flowers were created using the same general function, the results could look quite different.

Another important step was keeping the garden interactive. I wanted the player to be able to click somewhere in the environment and plant a flower at that position. This introduced a relationship between mouse input and the objects being created in the array. Rather than simply displaying a predetermined collection of flowers, the program could respond to the player's actions and gradually build a garden.

There were definitely moments where I had to stop and think about how all these pieces should fit together. I was learning that making something work visually was only one part of the process. I also had to think about how information was stored, how different functions communicated with one another, and how the program would update every frame without losing track of individual elements.

At this point, I was mainly concerned with getting the foundations working. I wanted to be able to plant flowers, see them appear in different locations, and watch them gradually grow. I wasn't focused on making the garden feel completely finished yet. Instead, I wanted to establish a reliable structure that I could build on in the following weeks.

This stage helped me understand how several of the programming concepts from class could work together in a single project. Arrays and objects gave me a way to organize information, functions helped structure the code, loops allowed me to manage multiple elements, and randomization gave the experience variety. More importantly, I was starting to see how these concepts could contribute to something creative rather than existing as separate exercises.

By the end of this stage, PARADISE was beginning to feel like an actual interactive project instead of just an idea. The garden had a visual foundation, and the main interaction was taking shape. I now had something I could experiment with and improve, which gave me a much clearer direction for the next stage of development.

![alt text](paradise-early.png)
VERY early screenshot.

## Final Project Week 3 — Late Development & Working Demo 

With the foundations of PARADISE in place, I started focusing on developing the main mechanics and bringing the different parts of the project together. At this stage, I already had a basic environment where I could plant flowers, but I wanted to make the experience feel more complete. I started looking at how the flowers behaved, how they were generated, and how I could make the garden feel less like a static drawing and more like a living environment.

One of the parts I enjoyed most during this stage was developing the flower-generation system. I wanted every flower to feel a little different, rather than having the player repeatedly plant identical objects. I started giving each flower its own randomized characteristics, including colour, size, number of petals, growth speed, and movement. I also worked with individual values such as the flower's seed and animation phase to give each one its own behaviour.

What I found particularly interesting was that I didn't need to manually design every possible flower. Instead, I could create one system that generated flowers using different combinations of values. The same drawing function could produce many different results depending on the information stored in each flower's object. This made me appreciate how useful randomization, objects, and functions could be when working together.

I also started thinking more about how the flowers should behave after being planted. I wanted them to grow gradually rather than appear fully developed immediately. This meant keeping track of their growth and updating it over time. I experimented with movement as well, giving the flowers individual swaying behaviour so that the garden would feel more organic. Small differences between flowers helped make the overall composition feel less repetitive.

As the main mechanics became more reliable, I began paying more attention to the visual experience. I experimented with details such as glowing flowers and a nighttime atmosphere, (like the shining stars and glowing moon), since I wanted the flowers to stand out against the darker background. I also worked on making the landscape feel cohesive without adding too many unnecessary elements. I kept returning to the idea that the flowers should remain the main focus, and that the player should have enough open space to create their own arrangement, like a canvas to be painted on.

Another important part of this stage was bringing the different programming systems together. The flowers needed to be generated, stored, drawn, and updated continuously. Their growth and movement had to work independently while still being part of the same garden. I found that organizing the project into separate functions made this process easier to manage. It also made me more aware of how important it is to structure code properly as a project becomes larger.

Eventually, I reached a point where I had a working demo that represented the main idea I originally imagined. I could plant flowers, watch them grow and sway, and create different compositions simply by interacting with the canvas. This was a satisfying milestone because I could finally experience the project as something more than individual programming experiments.

Having a working demo also helped me identify what was still missing. The garden looked and behaved the way I wanted in its basic form, but the environment itself could become more dynamic. I started thinking about how time could influence the experience and how different environmental conditions could affect the flowers. This opened the door to developing a more complete day-and-night cycle and weather system for the final stage.

Looking back, this was when I started feeling especially connected to the project. I enjoyed seeing how a relatively simple interaction could produce so many different outcomes. Every time I planted flowers in different positions, the garden developed its own composition. It wasn't a predefined illustration that everyone experienced in exactly the same way. Each player could create something different, and that became one of the most important qualities of PARADISE.

By the end of this stage, the central experience was working. I had moved from a basic idea and an early prototype to a recognizable interactive garden. Now, instead of focusing mainly on getting the core mechanics to work, I could start thinking about the smaller systems and refinements that would make the final experience feel complete.

![alt text](paradise-late.png)
![alt text](paradise-demo.png)
Screenshots of the working demo.


## Final Project Week 4 — Polishing & Final Build 

With the main mechanics working and a playable demo in place, I moved into the final stage of development. At this point, I wanted to focus on making PARADISE feel like a complete experience. Rather than introducing an entirely new direction, I started building on the systems that were already there and looking for ways to make the environment feel more dynamic and connected.

One of the biggest additions was the day-and-night cycle. I wanted the garden to change over time instead of remaining under the same lighting conditions throughout the experience. I worked on introducing the sun, moon, and stars, along with transitions between different times of day. This involved using time-based calculations to determine which part of the cycle the program was currently in. I also wanted the transitions to feel gradual, so I experimented with changing the sky colour during sunrise, sunset, moonrise, and moonset rather than having the background switch suddenly.

The stars were another small detail that helped establish the atmosphere. I wanted them to appear during the evening and nighttime, gradually fading in and out rather than simply switching on and off. I also added subtle twinkling to make the night sky feel a little more alive. These details weren't essential to the planting mechanic, but they helped create the peaceful atmosphere I had imagined when first developing the concept.

I also developed the weather system, introducing rain and periods of strong sunlight. I wanted these events to feel somewhat unpredictable, so I used randomization to determine when they would occur. At the same time, I didn't want players to potentially go through the entire experience without ever seeing them. I worked on a system that guaranteed one rainy night and one period of strong sunlight within every four cycles, while still randomly selecting when they would happen. Both events also had an effect on the flowers by temporarily accelerating their growth.

Another feature I added was flower decay, thanks to Sabine's suggestion. Initially, flowers could remain in the garden indefinitely, but I started thinking about how natural environments are constantly changing. I wanted planting something new to be part of an ongoing process rather than simply adding more and more flowers forever. I introduced a system that tracks how long each flower has existed. After a certain amount of time, flowers gradually fade away before disappearing completely. This created a small cycle of growth and decay, leaving room for new flowers to be planted.

Getting all these systems to work together was one of the more challenging parts of the final stage. Each feature had its own logic, but they also needed to communicate with the rest of the program. For example, the weather needed to influence flower growth, while the day-and-night cycle controlled the appearance of the sky and celestial elements. The flowers also needed to keep their individual characteristics while being updated continuously. I had to pay attention to how the different functions were organized and make sure that adding new features didn't interfere with the existing mechanics.

There were also smaller refinements that made a difference to the final experience. I adjusted the timing and transitions of different elements, worked on the fading effects, and made sure the visual atmosphere remained consistent. I was careful not to overcrowd the landscape with unnecessary decorations. I wanted to preserve the simplicity of the original concept and let the player's flowers remain the main focus.

Reaching the final build was especially satisfying because I could finally see how all the individual systems contributed to the same experience. The garden was no longer just a space where flowers could be planted. It had its own sense of time, changing environmental conditions, and a natural rhythm of growth and decay. Even though each system was relatively simple on its own, combining them created something that felt much more complete.

Looking back at the entire process, I think one of the biggest things I learned was how programming concepts can be used together to create an experience rather than just solve individual exercises. Arrays, objects, functions, parameters, loops, conditionals, randomization, and time-based calculations all became part of one project. I also learned that development doesn't always happen in a straight line. Sometimes I had to experiment, adjust something that wasn't behaving as expected, or rethink how a feature should work before it finally came together.

I'm particularly happy with the flower-generation system and the freedom it gives the player. Every garden can develop differently, and I like that there isn't one intended result. Ultimately, PARADISE became the kind of project I wanted to make: something interactive, creative, and enjoyable to explore. What started as a simple idea for a little tropical garden gradually became a living digital environment, and seeing that transformation through to the final build was one of my favourite parts of the course.


![alt text](paradise-final-night.png)
Screenshot of the final build at night with the rain weather effect. 

![alt text](paradise-final-day.png)
Screenshot of the final build at day with the strong sunlight weather effect. 


