# Introduction
This is a **CodinGame C++ Framework** (**CGF** for short) which was made to allow you to focus on solving CodinGame puzzles and make it easier to manage and share your code between puzzles.

This was made with a Windows/Visual Studio local work environment in mind.

## Focus on Solving Puzzles
In order to keep you from getting distracted from working on puzzles this framework provides the following:

* **Generate the skeleton of a solution** for CodinGame puzzles from a puzzle name
* **Code generation** to help write **input parsing and logging code**
* A tool to parse the logs to **generate input for offline/local debugging**
* Use the [Dear ImGui](https://github.com/ocornut/imgui) integration to **visualize your algorithms**

## Easier Management
To keep things tidy and help you reuse code between different puzzles **CGF** brings:

* **Visual Studio project/solution generation** to gather all CodinGame puzzles into one solution, having **one project per puzzle** and a project for common code
* The ability to **write code in multiple files** while still being able to merge all the code into one file for submission to CodinGame, providing the leeway to organize code more cleanly and reuse code more easily

## Helpers

**CGF** comes with a few batch files to help with the following:

* Create puzzle solution skeletons
* Generate the Visual Studio projects and solutions
* Run the code generator
* Compile the code for submission to CodinGame
* Run the log parser

# What to Know

As a user of **CGF** you ideally know a bit of C++ and have already solved a couple of CodinGame puzzles so that you are familiar with the steps involved such as parsing the inputs, writing the solution logic and outputting the results. Knowing a bit of C# - enough to declare a class with fields - is also a plus. C# is used to generate C++ code for inputs. If you don't know C#, don't fret, this documentation will help and has some examples. The framework also comes with two puzzle solutions to show you how to use it.

Note that this does require you to either use git to pull the submodule or download the appropriate version of Dear ImGui yourself.

# Documentation #
* [[Prerequisites]]
* [[Overview]]
* [[Solving Your First Puzzle]]
* [[Attribute Reference]]
* [[Sample Solutions]]
* [[Misc Productivity Tips]]