This is intended to go in a bit more detail into the different elements that make up CGF.

- [Framework Overview](#framework-overview)
- [Folder Structure](#folder-structure)
- [Puzzle Structure](#puzzle-structure)
- [Solution and Project Structure](#solution-and-project-structure)
- [CodingFramework](#codingframework)
- [Generating Puzzle Solution Skeletons From Templates](#generating-puzzle-solution-skeletons-from-templates)
- [Code Generation](#code-generation)
- [Visualization](#visualization)
- [Using the Preprocessor to Generate a File for CodinGame Submission](#using-the-preprocessor-to-generate-a-file-for-codingame-submission)
- [Solution Configuration](#solution-configuration)
- [Batch Files](#batch-files)
  * [bootstrap.bat](#bootstrapbat)
  * [cleanup_generated.bat](#cleanup_generatedbat)
  * [generate_Code.bat](#generate_codebat)
  * [generate_FilesForCodingame.bat](#generate_filesforcodingamebat)
  * [generate_ProjectsAndCode.bat](#generate_projectsandcodebat)
  * [generate_Puzzle.bat](#generate_puzzlebat)
- [Private Batch Files](#private-batch-files)
  * [_generate_Projects.bat](#_generate_projectsbat)
  * [_generate_ProjectsForCodeGen.bat](#_generate_projectsforcodegenbat)
  * [_generate_PuzzleLogFiles.bat](#_generate_puzzlelogfilesbat)
- [Summary of Particularities of Working With This Framework](#summary-of-particularities-of-working-with-this-framework)

# Framework Overview
**CodinGame C++ Framework (CGF)** is a C++ framework for CodinGame that has a goal of making you more productive at solving puzzles. It uses classes defined in C# tagged with specific attributes to generate C++ code used to parse inputs for the puzzles. The parsing and code generation is done using a combination of Roslyn, C# and T4 text templates. It uses Sharpmake to generate a solution which gathers all the puzzles projects together. It uses the C++ preprocessor to merge the contents of all the different files used to solve one puzzle into one file for easy submission to CodinGame. It already has [Dear ImGui](https://github.com/ocornut/imgui) integrated with a helper to initialize Dear ImGui to make it easy to visualize your algorithms. Finally it also provides some tools to generate the skeleton of solutions to puzzles and parse logs to generate inputs for local debugging. This comes with a set of batch files to trigger the different elements of this framework.

# Folder Structure
```
\bin                                | Puzzle and tool executables
\build                              | Projects and solution
\cgfCore                            | Core code used for tools that are not included in the code generated for CodinGame
\cgfImGui                           | Code that wraps the Dear ImGui intialization to make it easy to drop into a puzzle and start using ImGui
\codingameFramework                 | Shared source files that aren't specifically part of any puzzle
\codingamePuzzles                   | Puzzle files, one cpp per project folder
    \[OptionalFolder\][PuzzleName]  | Puzzles can be in sub-folders which will translate to a hierarchy of filters in Visual Studio
    \...
        \source                     | Source files for individual puzzles, one cpp per project folder
        \generated                  | Generated source files by code generator go here
\data                               | Puzzle log related files. Projects will have their working directory set to this folder.
\dependencies                       | Other projects used within CGF
    \Sharpmake                      | Sharpmake - a project/solution generator written in C#
    \imgui                          | Dear ImGui - a bloat-free GUI API
\tools                              | Contains various tools and batch files that help working with the framework
    \CGFCodeGenerator               | Code generator code and solution
    \CGFLogParser                   | Project that generates a clean input log for local debugging from a CodinGame IDE output
    \CGFPuzzleGenerator             | Project to generate initial puzzle code from template
    \CGFPuzzleTemplate              | Template for initial puzzle code, used by the file generator
    \Sharpmake.CGF                  | The CGF Sharpmake files to generate the projects and solutions for the puzzles and some tools
```
# Puzzle Structure
```
\codingamePuzzles
    \[OptionalFolder\][PuzzleName]
        \source
            \[PuzzleName].cpp               | Main puzzle source file. Every puzzle should only contain one cpp file
            \[PuzzleName]InputData.cs       | C# source file that define the puzzle's input data
            \[PuzzleName]InputData.user.inl | Generated if not there or if it hasn't been modified by hand (uses a hash to determine this), meant to be used when the [[Extend]] attribute is present on a type
        \generated
            \[PuzzleName]InputData.h        | C++ header file generated from the .cs file
            \[PuzzleName]InputData.inl      | C++ inline file generated from the .cs file
```

In general the CGF prefix is added to things that can be considered as part of the framework whereas your code will end up in the folders prefixed with codingame.

# Solution and Project Structure
[Sharpmake](https://github.com/ubisoftinc/Sharpmake) is used to generate the project files for the different puzzles. Sharpmake is a project generator where both the generator and the project definition files are written in C#.

Each puzzle has it's own project which is generated based on the presence of .cpp files within the codingamePuzzles sub-folders. Furthermore, as CodinGame essentially only allows one file per puzzle, the .cpp file is used as the starting point to generate the final file to be sent to CodinGame. For these reasons there should only be one .cpp file in each puzzle folder. A project is also generated for the contents of the codingameFramework folder, the project where all the shared code resides. Move whatever code that can be used by more than one puzzle in this project.

Each puzzle project has a .cpp file for the puzzle, .cs files for the definition of structures of what needs to be parsed for the puzzle and additional .h/.inl files as needed for your own code. These files should reside in the *source* folder. The .h/.inl files act as a replacement for .h/.cpp files because, as mentioned above, there should only be one .cpp per puzzle. Unfortunately, this means that the .h file must include the .inl file at the end to allow for everything to be merged into one file. See [Using the Preprocessor to Generate a File for CodinGame Submission](#using-the-preprocessor-to-generate-a-file-for-codingame-submission) for more info.

A *generated* folder within each project folder is where all the generated code will be located. No files should be manually added to this folder.

Shortcuts:

* [generate_ProjectsAndCode.bat](#generate_projectsandcodebat)

Note:

If updating Sharpmake make sure to compile it and commit the generated binaries in ```dependencies\bin\Sharpmake\```.

# CodingFramework
CodingFramework is the project where all the code that is common between different puzzles should reside. It comes with a small utilities to help writing puzzle solutions.

* There is a concept of running the puzzle locally and running it on CodinGame.
   * ```CODING_LOCALDEBUGGING``` is defined when working locally. This allows us to change some behaviors like where input is obtained from when running locally vs on CodinGame, or to enable some optimizations options when being compiled on CodinGame.
* The input provider is wrapped so that when debugging locally it gets inputs from a file and when running on CodinGame it gets input from ```std::cin```.
* A logging utility exists to log the inputs obtained on CodinGame so that they can be parsed by the log parser to generate inputs when debugging locally.
* There is a define to assert that a condition is true and force a crash otherwise, ```CODING_ASSERT```, to be used when asserting that situations cannot occur.
* Standard library headers must be treated differently and ```CODING_EXLUDESYSTEMHEADERS``` was introduced to cope with that.
* A type, LineString, which consumes a full line of input as a string.

# Generating Puzzle Solution Skeletons From Templates
In order to get you quickly started on solving puzzles **CGF** provides a template to generate the skeleton of solutions for CodinGame puzzles. You just need to run a batch file and enter the name of the puzzle. This calls a small tool in ```tools\CGFPuzzleGenerator``` that uses the templates provided in this framework to generate the core set of files to start solving the puzzle: a [PuzzleName].cpp file containing the skeleton of a solution and a [PuzzleName]InputData.cs file in which you define the structures needed to parse the puzzle inputs.

The template .cpp file includes some pragmas to enable some optimizations when compiling the code on the CodinGame platform.

Shortcuts:

* [generate_Puzzle.bat](#generate_puzzlebat)

# Code Generation
Every puzzle has inputs that need to be parsed and fed to the puzzle solution logic. This kind of code needs to be rewritten for each puzzle and can be a bit repetitive to write. As such, **CGF** provides a solution through code generation to ease the process of writing the serialization code.

You start by creating a .cs file in one of the source folders or by using the .cs file generated from the template. You then define a C# class with members that need to be serialized. Note that the order of the members is important as it is the order in which they are serialized. It's also important to note that every member represents one line of input unless otherwise specified. See the code generation [[Attribute Reference]] for more information on the different attributes that can be used to customize the serialization behavior.

For your class members you can use the types exposed by the codingFramework project such as ```LineString```, which comes with the framework, or your own added types. You can also use the following base C# types that will be converted to their equivalent C++ types:

* int
* uint
* long
* ulong
* float
* double
* string
* bool

If more types are needed a conversion can be added in ```CGFParserUtils.GetCPPStringForType``` in ```tools\CGFCodeGenerator\CGFCodeGenerator\CGFCodeGenerator\Core\CGFParserUtils.cs```. The code generator can be rebuilt with ```tools\CGFCodeGenerator\CGFCodeGenerator.sln```.

For arrays use must use the array attribute, [[Array]]. This was done this way to support arrays whose size depend on another member which is serialized before the array. The array attribute currently supports up to 2 dimensions but can be easily extended to more if needed. Array dimensions using a fixed size will be converted to ```std::array``` while dimensions using a variable size based on another member will be converted to ```std::vector```.

The framework will take the .cs file and parse it using [Roslyn](https://docs.microsoft.com/en-ca/dotnet/csharp/roslyn-sdk/). The result is then used to generate the serialization code using [T4 text templates](https://docs.microsoft.com/en-us/visualstudio/modeling/code-generation-and-t4-text-templates). For every .cs file the code generator will create a .h and .inl file in the *generated* folder and a .user.inl file the *source* folder. The .user.inl file is used when specifying the [[Extend]] attribute. This attribute is used to allow you to add custom code to a serialized type as well as optionally override the serialization code. The .user.inl file will be regenerated as long as it hasn't been modified by hand. In order to determine if the file has been modified it uses a hash stored in the file and compares it with the hash of the file. If they match then the code generator is free to regenerate the file. Both the .user.inl and the .inl file are included by the .h file. As such, only the .h file needs to be included in other files.

Shortcuts:

* [generate_Code.bat](#generate_codebat)
* [generate_ProjectsAndCode.bat](#generate_projectsandcodebat)

# Visualization

Some puzzles benefit from having some visualization to know what is happening with your algorithm. [Dear ImGui](https://github.com/ocornut/imgui) was integrated in order to help with this part. A drop-in helper, ***CGFImGui***, was added to take care of initializing the window, DX11 rendering device, and Dear ImGui. You can simply drop this helper into your puzzle solution code and call ***UpdateFrame*** every loop iteration. Then, just write the visualization code needed directly using the Dear ImGui API. Look at SampleOnboardingWithImGui for an example of how to use Dear ImGui.

# Using the Preprocessor to Generate a File for CodinGame Submission
***CGF*** uses the C/C++ preprocessor to allow you to work in many files and combine everything into one file for submission to CodinGame. The preprocessor is the first step in the compilation process that deals with all the preprocessor directives such as #include, #define, #if defined, etc. #if defined statements allows you to conditionally select different parts of the code to compile based on the stated conditions. #define macros will be replaced by the resolved macro. #include will be replaced by the contents of the included file.

One particularity about #include statements is that we only want the includes to be replaced by the preprocessor when dealing with our includes in order to combine everything into one file. However, we do not want this behavior for system includes, that is includes from the standard library. The way around this in this framework is to precede system includes with the ```CODING_EXLUDESYSTEMHEADERS``` macro for code that is submitted to CodinGame. Concretely it is used like the following:

```
#if !defined(CODING_EXLUDESYSTEMHEADERS)
#include <iostream>
#else
CODING_EXLUDESYSTEMHEADERS#include <iostream>
#endif
```

```CODING_EXLUDESYSTEMHEADERS``` is only defined to nothing when generating the files for CodinGame submission. Otherwise it is not defined. Thus, the end result of the above example will generate ```#include <iostream>``` both when compiling normally and when only running the preprocessor. A bit of a pain but workable!

Shortcuts:

* [generate_FilesForCodingame.bat](#generate_filesforcodingamebat)
    * **Note:** This will generate a link error for each .cpp file as the build process still expects an .obj file to be generated for each .cpp. The resulting .i file can still be used if it compiles correctly!

# Solution Configuration

The solution has three configurations:

* Debug
    * Used for working locally and you want more debug info.
* Release
    * Used for working locally and you want more performance.
* PreprocessToFile
    * Used for generating files to submit to CodinGame. Files are generated with the following path: temp\intermediate[INSERT_PROJECT_NAME]_win32_retail[INSERT_PROJECT_NAME].i. You can also use [generate_FilesForCodingame.bat](#generate_filesforcodingamebat) to compile the PreprocessToFile configuration.

# Batch Files
These utilities are found under the ```tools\``` folder.

## bootstrap.bat
First batch file that should be run to complete the CGF setup so that tools are compiled and ready to be run.

## cleanup_generated.bat
Deletes the generated source files in codingameFramework and codingamePuzzles.

## generate_Code.bat
Runs the code generation on the codingame solution.

## generate_FilesForCodingame.bat
Builds the merged code files to be submitted to CodinGame. These files are generated at the following path: temp\intermediatePROJECT_NAME_win32_retailPROJECT_NAME.i.

Note: This will generate a link error for each .cpp file as the build process still expects an .obj file to be generated for each .cpp. The resulting .i file can still be used if it compiles correctly!

## generate_ProjectsAndCode.bat
Runs the following batch files in order:

1. [_generate_ProjectsForCodeGen.bat](#_generate_projectsforcodegenbat)
1. [generate_Code.bat](#generate_codebat)
1. [_generate_Projects.bat](#_generate_projectsbat)

This generates projects twice. The first time only the C# projects are generated for use by the code generation. Once the code generation has run and has potentially generated new files we run the project generation a second time but this time generating both cpp and C# projects.

## generate_Puzzle.bat
Generates the skeleton of a solution for a specific puzzle using the templates provided. It then runs [_generate_PuzzleLogFiles.bat](#_generate_puzzlelogfilesbat).

# Private Batch Files
These are not meant to be called manually and are instead used by other batch files.

## _generate_Projects.bat
Generates the projects and solution from the available .cs and .cpp files.

## _generate_ProjectsForCodeGen.bat
Generates the projects and solution from the available .cs files.

## _generate_PuzzleLogFiles.bat
Creates two files:

1. An empty log file for the specified puzzle that is to be used to paste in log from the CodinGame IDE
1. A batch file that runs the log parser on the text file and generates a new file containing a set of inputs that can be used to debug a puzzle locally.

# Summary of Particularities of Working With This Framework
* One cpp per project
* Use .h and .inl instead of .h and .cpp, and include the .inl at the end of your .h
* When running locally it will try to read inputs from [PuzzleName].txt, when running on CodingGame it will read it from ```std::cin```
* ```CODING_LOCALDEBUGGING``` is only defined when working locally
* All system includes must be preceded by ```CODING_EXCLUDESYSTEMHEADERS```. This is needed to avoid having the preprocessor including the system file when generating a file for CodinGame.
    * System include example: ```CODING_EXCLUDESYSTEMHEADERS#include <iostream>```
    * User include example: ```#include <codingame/defines.h>```
* The Logging class is used to output the input data logs so that they can easily be parsed. Lines starting with ```Log:``` will be considered as input data.
    * ```Logging::LogDebug``` can be used to log any additional debug logs needed.
    * You can also use ```printf``` and other logging methods as long as you don't precede your logs with ```Log:``` to avoid confusing the log parser.