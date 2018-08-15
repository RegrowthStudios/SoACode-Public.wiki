# Overview

These following standards are the ideals we want to hold to in terms of naming, commenting and formatting of code. Pull requests are unlikely to be denied for not adhering strictly to this list, however we request contributors make every attempt to hold to it for the sake of consistent readability. Pull requests that deviate significantly are likely to be turned away for revision.

Due to the nature of the codebase prior to becoming open-source, some of the code already violates these standards, as such contributions that simply bring code into alignment with these standards are very welcome and perhaps are a good way for new contributors to get involved!

The standards are split into the following sections:
* [Commenting](#commenting)
* [Naming](#naming)

# Commenting

This is a simple one: all code that does something remotely more complex than iterating over an obvious range of things should be commented. Note that comments are both for other contributors looking at the code directly, as well as for automated building of doxygen documentation, as a result all comments should follow the standards set out by the [doxygen website](https://www.stack.nl/~dimitri/doxygen/manual/docblocks.html). We currently follow the Qt style of:
    
```c++
//! Line comment.
/*!
 *  Block Comment.
 */
//!< Inline line comment.
/*!<
 *   Inline block comment.
 */
```

While ideally all functions and variables get a comment for description, sometimes they are very obvious in functionality and thus this is not necessary. An example of this is in the UI folder of Vorb, where each UI element has a few dozen getter and setter functions for various stylistic and behavioural properties, such functions have obvious behaviour and needn't be commented.

Comments that are written should be as concise as possible and precisely explain the behaviour, intended usage, and considerations taken or that may need to be taken in the future for the thing being commented. To improve understanding, and to improve doxygen documentation utilise the following in your comments:
* `\brief` to provide a one-sentence description of the behaviour of a piece of code.
* `\pre` to say what the method's preconditions are.  
* `\warning` to warn users about thread-safety or hidden side-effects.
* `\tparam` to provide the list of template parameters a thing has.
* `\param` to provide the list of parameters a function takes.
* `\returns` to say what the function returns.

Comments should be provided at the:

#### File level

```c++//
// AssetLoader.h
// Vorb Engine
//
// Created by Cristian Zaloj on 13 Feb 2015
// Ported to Vorb by Benjamin Arnold on 4 Jun 2015
// Copyright 2014 Regrowth Studios
// MIT License
//

/*! \file AssetLoader.h
 * \brief Handles loading assets.
 */
```

#### Class level

```c++
/*! 
 * \brief The base class for UI element kinds.
 */
```

#### Function level

```c++
/*!
 * \brief Obtain a new object.
 *
 * Objects created using this method should be recycled in
 * order to preserve memory.
 *
 * \tparam Args: Types of constructor arguments.
 * \param args: Argument values for object constructor.
 * \return A pointer to an object.
 */
template<typename... Args>
CALLEE_DELETE T* create(Args... args);
```

#### Block level

```c++
// Find the next free slot.
do {
    i = m_oldestFreeSlot % m_tilesPerPage;
    pageIndex = m_oldestFreeSlot / m_tilesPerPage;

    // If we need to allocate a new page.
    if (pageIndex >= m_pages.size()) {
        addPage();
    }

    // Since we are mapping single textures, we know this is the oldest free.
    m_oldestFreeSlot++;
} while (m_pages[pageIndex][i] == true);

// Mark this slot as not free.
m_pages[pageIndex][i] = true;
```

#### Variable level

```c++
f32v2 m_positionPercentage = f32v2(-1.0f); //!< Position as percentage of parent dimensions.

// or

//! Position as percentage of parent dimensions.
f32v2 m_positionPercentage = f32v2(-1.0f); 
```

### Visual Assist Macro
If you are working in Visual Studio, and have the Visual Assist extension (we strongly suggest you take a look at it if you don't!) then you can use the following as a macro for generating function-level comments:
(remember trailing newline):
```c++
/*!
 * \brief $end$
 *
 *
 *
 * \param $MethodArgName$: 
 * \return 
 */
```





# Naming

The following are the rules regarding naming variables, classes, enums etc.

#### Local/Public Variables
Local/Public variables will be Camel Case. Ex: `myVar`

#### Private Variables
Private variables will be Camel Case with an "m_" in front. Ex: `m_myVar`

#### Functions
Functions (all of them) are also Camel Case. Ex: `myFunc()`

#### Classes
Class names will be Pascal Case. Ex: `MyClass`

#### Constants
Constants are all caps, separated by underscores. Ex: `MY_CONSTANT`

#### Enums
Enum names are Pascal case, and values are written like constants. We prefer enum classes instead of just enums where possible.

```c++
//For small enums
enum class MyEnum {  ENUM_1, ENUM_2 };

//For large enums
enum MyEnum {  
    ENUM_1, 
    ENUM_2,
    ...
};

//Then to call an enum, you use
MyEnum::ENUM_1;
```

In either case, naming of enum values may include a common prefix:

```c++
enum Jersey {
  JERSEY_HOME,
  JERSEY_AWAY,
  JERSEY_ALTERNATE
};
```

#### Switch Blocks
Switch blocks should be organized with the following indentation. They should also attempt to use default
whenever possible.
```c++
switch (value) {
case 0:
case 1:
    // Code
    break;
case 2:
    // Code
    break;
default:
    // Code
    break;
}
```

#### Pointers and References
C++ pointers and references should have their reference symbol next to the type rather than to the name.

```c++
float* savePercentages; 
// NOT: float *savePercentages; or float * savePercentages; 

int& numCups;   
// NOT: int &numCups; or int & numCups;
```

Naming pointers specifically should be avoided.
```c++
Puck* puck; // NOT: Puck* puckPtr;
```

#### Object Name
The name of the object is implicit, and should be avoided in a method name.
```c++
puck.getDensity();    // NOT: puck.getPuckDensity();
```

#### Terms Get/Set
The terms get/set may be used where an attribute is accessed directly.
```c++
player.getNumber();  
player.setNumber(number);  
stick.getFlex();
stick.setFlex(flex);
```

#### Term Initialize
The term initialize should be used where an object or a concept is established.
```c++
rink.initializePaintedLines();  
video.initializeOnScreenScore();
```
#### Variables for GUI Components
Variables representing GUI components should be suffixed by the component type name.
Ex: `scoreboardText`, `mainWindow`, `fileMenu`

#### Iterator Variables
Iterator variables should be called `i`, `j`, `k` ect. or `y`, `z`, `x`, depending on how they are used
```c++
//iterating through an array
for (int i = 0; i < numGoals); i++) {
    goals[i].playVideo();
}
//Iterating through a chunk
for (int y = 0; y < CHUNK_WIDTH; y++) {
    for (int z = 0; z< CHUNK_WIDTH; z++) {
        for (int x = 0; x < CHUNK_WIDTH; x++) {
        …
```
#### Prefix `is`
The prefix is should be used for boolean variables and methods.
`isGoodGoal`, `isRetired`, `isWinningTeam`.
Occasionally the `has`, `can`, `should`, `in`, and `want` prefixes will be better choices.

#### Complement Name
Complement names must be used for complement operations
`get/set`, `add/remove`, `create/destroy`, `start/stop`.

#### No Abbreivations
```c++
computeGoalsAgainstAverage();  // NOT: compGlsAgstAvg();  
```

#### No Negated Boolean Names
```c++
bool isRetired; // NOT: isNotRetired or isNotPlaying
```

#### Macros 
Macros should be written as constants - all caps and underscores between words.
```c++
#define VORB_MAYBE_UNUSED [[maybe_unused]]
```

#### Includes
In header files, use minimal includes and forward declaration if possible.
In source files, includes should be laid out in the following block order, 
and A-Z within blocks (except for the first two includes):
```c++
#include "stdafx.h"
#include "HeaderForMyFileIfItExists.h"

#include <systemfiles>
#include <standardfiles.h>

#include <ThirdParty/dependencies.h>
#include <ExternalProjectReferences.h>

#include "MyProjectFiles.h"
```

