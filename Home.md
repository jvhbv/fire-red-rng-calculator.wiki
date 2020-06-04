# Welcome to the gen 3 rng calculator wiki!

You've reached the roadmap for why this application works and possible future additions to the application.

## How does this thing even work?

To be completely honest, the application itself is pretty simple. Looking at the source code, which I tried to make as readable and concise as I could, you can see there are 3 major sections in how the application runs, those being the initialization, questions, and the actual calculation and display of the RNG values.

Let's break it down step-by-step to figure out how it works, starting with the initialization.

### Part 1- The Initialization
Immediately at the start of the C# source code (after the dependency declarations, namespace declaration, class creation, Main method creation, and comments), you have a ton of different variables all being declared at once. Each one of these variables serves a purpose, and if you were to delete one of them, then the whole application would fall apart. But let's look at each variable and see what they do.

Luckily, I put comments after each variable giving a brief description of what they are doing in the application, so I'll just elaborate on those descriptions.
1. First, you have `string repeat = "";`, now this variable is used a couple times in the code for exactly the reason you might expect based on the name and comment, it is first used to store the data you type in when you are prompted to type how many times you want the calculator to run, then it is later used once again in calculation and display, but we'll get to that when we get there. There is actually a reason that it is set equal to "" rather than just being declared, and it's to get around a compiler limitation because of how it's question works.
2. Next, you have `string rngInitSeed = "";`, this variable is also used a couple times in the code for very similar reasons, but this time it's used to store the data you type in when prompted to type the initial seed hex value. Similarly to the last one, we'll get to the usage in calculation and display in a bit, and it's also set equal to "" for the same reason that the last one was.
3. Coming up after that, you get to `string rngBaseNumOne = "41C64E6D";`. This variable is used only once in the program, but it is perhaps one of the most important pieces. This is because the value it's set to ("41C64E6D") is actually one of the fixed numbers used in the RNG equation. When it's used, it's converted to decimal in order to make the math easier to follow for a human, but we'll approach that when we reach its use in calculation and display.
4. Directly following it is `string rngBaseNumTwo = "6073";`. The usage of this variable is essentially identical to the previous one, being the second (and last) fixed number used in the RNG equation, and also being converted to decimal later in calculation and display.
5. Now we come across the first different variable type used in initialization, `bool critsearch = false;`. Long story short, a bool (which is short for boolean) is just a variable that stores either "true", "false", or nothing. This variable is used several times in the code, but is first used to store the value of your response to the question of whether you want to search for only crit frames. It is set to false here in order to make some things work in calculation and display.
6. Right after that, we arrive at `string critAsk;`. This variable is used to store your actual response to the question of whether you want to search for only crit frames, with actual response referring to the characters you type rather than the arbitrary value of those characters set in the questions.
7. Look to the next variable and you have `bool rollSearch = false;`, which is essentially identical to the first boolean we looked at, although this time being used to store the value of your response to the question of whether you want to display only crit max damage roll pairs.
8. Moving on, you get to `string rollAsk;`, which also has the same function as #6, only this time being used for the max roll crit combo.
9. `int subCalc;` is up next, which is the first instance of an actual int variable type being used (an int stores the actual value of a number rather than just the text character). Basically, it is used in calculation and display as a temporary replacement for another variable (specifically `firstCalc`) initialized later in the code, as the crit roll combo searches require a special sort of loop which we'll address later on.
10. Directly following this, you find `int subLoopCount = 1;` which is used in a very similar fashion to another variable (`repeated` to be exact) found later on in the program. The major differences are that this int is only used during the special crit roll combo search loops, and it can not be influenced by anything you input yourself.
11. After that, you get to `string subHex = "FFFFFFFF";`, which follow the pattern of the last few variables in that it just replaces another variable during the crit roll combo loops (this time it's `hexResult` being replaced) the reason it's set to "FFFFFFFF" is that when I was attempting to compile while it was not set to an arbitrary value, I was thrown compiler errors for unknown reasons.
12. Only 5 more of these, whew. Anyway now we have `int finalFrame;`, which is used only when the crit roll combo loop finds a match on the roll loop, and all it is used for is to display the frame number next to the roll match, which is obtained by adding 5 to the number of times the calculator has completed the main loop.
13. Moving to the most recent additions to the initialization section, you find `int parseAttempt;`. This particular variable isn't actually used for anything that furthers the calculations, but rather it is just mandatory that there be an extra int because the `int.TryParse` functions in questions need an int to output whatever the final result of their parse attempt is.
14. `CultureInfo provider = CultureInfo.InvariantCulture;` is also a mandatory variable that you need when running `int.TryParse`, but only when you need a custom number style to parse from (aka hexadecimal), so it is therefore just another byproduct of having those functions to prevent crashes.
15. When you get to `bool initSeedParse = false;`, you've arrived at the boolean responsible for keeping you in the initial seed hex question if you don't enter actual hexadecimal characters. It is set to true and allows you to continue if you enter hex-compatible characters when you submit your response to the question.
16. Lastly, `bool repeatInputParse = false;` is identical in function and usage to the previous boolean, but this time it's responsible for the number of times to repeat question, and only parses accepts decimal characters.


### Part 2- The Questions
From here I'm going to dive into a bit more technical explanations until I get enough time to simplify the explanation. Got it? Good. This section also assumes you read through Part 1 if you want to know all there is to know about the program.

For the first question, you have a simple `while` loop that receives your response to the initial seed hex value, then runs a quick `int.TryParse` using hexadecimal numbers testing if you input the correct form of characters, and if not, it sends you back to the beginning of the question.

The second question is essentially identical in structure, with the only notable difference being that it only accepts decimal numbers for its `int.TryParse`.

The third question is quite different in structure comparatively, as it only wants to have 2 possible outcomes, either true or false. This is achieved by using a quick `IndexOf` query on the string you input to see if the first letter is a "y" or a "Y", leaving it false if it doesn't find it, and setting it true if it does find it.

The fourth question is similar to the third, with the only notable difference being that, before it asks you the question, it checks if you answered yes to the previous one by using a quick `if(){}` statement checking whether the boolean controlled by question 3 is set to true.