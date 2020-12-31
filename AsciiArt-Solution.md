[AsciiArt](https://www.codingame.com/ide/puzzle/ascii-art) is a puzzle classified as easy available on CodinGame. It is a puzzle where you are given a word to write out in ascii art in the format provided as input.
This page assumes that you've already solved the [Onboarding](Onboarding-Solution) puzzle with the help of this framework.

- [Input Setup](#input-setup)
- [Input Processing](#input-processing)
- [Coding the Puzzle Solution](#coding-the-puzzle-solution)
- [Submitting the Solution to CodinGame](#submitting-the-solution-to-codingame)

# Input Setup
You will receive 4 sets of inputs at the start of the puzzle which is called global input this in framework. This puzzle does not provide any frame inputs.

The input will contain the following:

* one line for the width of a letter in the ascii format provided
* one line for the height of a letter in the ascii format provided
* one line containing a string to write out in ascii
* a series of lines of the height provided representing the ascii art format to output the above string in

# Input Processing
Follow the puzzle solving steps up to [Step 4 of Solving Your First Puzzle](Solving-Your-First-Puzzle#setup-per-puzzle). This page will assume that you used AsciiArt as your puzzle name.

Start by opening ```AsciiArtInputData.cs``` to work on describing the input format for the code generator. In this case we don't have any frame data so we can remove the ```AsciiArtFrameInputData``` class.

For the global data you can see that there are a few lines of input where we need to read the whole line. In order to do this we will use the ```LineString``` class which is provided by this framework to do exactly that. ```LineString``` is simply a wrapper around a string with but with a [[Serialize]] attribute with the ```SerializeFlags.CallbackFullLine``` flag. It implements custom serialization code in the ```LineString.user.inl``` file to read and write a full line.

Back to the input, we first read the width and height inputs as ints. We can then use the ```LineString``` to read the string to output in ascii. And finally, we need to read ```height``` number of string lines. To do this we read the next set of inputs with a ```LineString``` with the [[VariableSizeArray]] attribute using the height variable name as the parameter to the attribute. This can look like the following:

```c#
[GlobalData]
public class AsciiArtGlobalInputData
{
    public int m_Length;
    public int m_Height;
    public LineString m_Text;

    [VariableSizeArray("m_Height")]
    public LineString m_AsciiArtRows;
}
```

With ```AsciiArtGlobalInputData``` done, we can now proceed to [Step 6 of Solving Your First Puzzle](Solving-Your-First-Puzzle#setup-per-puzzle) and work on the solution.

# Coding the Puzzle Solution
Starting with the main in the AsciiArt's solution skeleton, we can get rid of the whole game loop as there isn't any frame data.

```c++

int main()
{
    Game game("AsciiArt.txt");
    std::istream& dataStream = game.GetDataStream();

    AsciiArtGlobalInputData globalData;
    dataStream >> globalData;
    Logging::GetInputDataStream() << globalData;

    return 0;
}

```

Quickly going over this version of the solution, we first go over all the letters of m_Text and determine their index into the provided ascii art table. With the calculated indices we can output the ascii art letters line by line, letter by letter.

The final solution can look something like this:


```c++

#if !defined(CODING_LOCALDEBUGGING)
#pragma GCC optimize "O3,omit-frame-pointer,inline"
#endif

/////////////////////////////////////////////////////////////////////////////////////
// System includes

#if !defined(CODING_EXLUDESYSTEMHEADERS)
//#include <iostream>
#else
//CODING_EXLUDESYSTEMHEADERS#include <iostream>
#endif

/////////////////////////////////////////////////////////////////////////////////////
// Includes

#include <codingame/game.h>
#include <codingame/logging.h>

#include <AsciiArtInputData.h>

/////////////////////////////////////////////////////////////////////////////////////

int main()
{
    Game game("AsciiArt.txt");
    std::istream& dataStream = game.GetDataStream();

    AsciiArtGlobalInputData globalData;
    dataStream >> globalData;
    Logging::GetInputDataStream() << globalData;

    const int textLength = globalData.m_Text.m_String.size();
    const char* text = globalData.m_Text.m_String.c_str();
    std::vector<int> letterIndices;
    letterIndices.reserve(textLength);

    //Determine letter index
    for (int i = 0; i < textLength; ++i)
    {
        const char letterValue = text[i];
        int index = 0;
        if (letterValue >= 'a' && letterValue <= 'z')
        {
            index = letterValue - 'a';
        }
        else if (letterValue >= 'A' && letterValue <= 'Z')
        {
            index = letterValue - 'A';
        }
        else
        {
            index = 26; //Question mark
        }

        letterIndices.push_back(index);
    }

    //Output ascii art
    for (int height = 0; height < globalData.m_Height; ++height)
    {
        for (int letterIndex : letterIndices)
        {
            const int characterOffset = letterIndex * globalData.m_Length;
            std::cout << globalData.m_AsciiArtRows[height].m_String.substr(characterOffset, globalData.m_Length);
        }

        std::cout << std::endl;
    }

    return 0;
}

```

# Submitting the Solution to CodinGame #
We can now proceed and finish the steps in [Solving Your First Puzzle](Solving-Your-First-Puzzle#setup-per-puzzle) to generate the code for submission to CodinGame and submit it.