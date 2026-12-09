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

text

screenshot

## Final Project Week 2 — Early Development

text

screenshot

## Final Project Week 3 — Late Development & Working Demo 

text

screenshot

## Final Project Week 4 — Polishing & Final Build 

text

screenshot



