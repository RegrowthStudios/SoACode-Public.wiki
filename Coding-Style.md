The following are the rules regarding coding style; naming and formatting conventions.

# Naming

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




# Formatting

#### Class Level

Access specifiers are unindented, and we place private member variables at the end of the class. Where possible please stick to vertical alignment of blocks of code.

```c++
class MyClass {
public:
    MyClass();

    void publicAPIMethod();

    HandleType publicHandle;
protected:
    void protectedMethod();
private:
    void privateMethod();

    f32   m_privateVar1;
    ui16* m_privateVar2;
};
```

#### Assignment Level

There's no need to be all compact, give code space to breathe so in the general case with multiple parentheses or other complexities code will be easier to read:
```c++
int count = 0;
```

#### Maths Level

Maths is hard to read, compilers can optimise it. Please, please break it down into edible chunks and comment!
```c++
rotationTheta = 0;
glm::vec3 eulerAngles(0, rotationTheta, axialZTilt);
rotateQuaternion = glm::quat(eulerAngles);
rotationMatrix   = glm::toMat4(rotateQuaternion);

double mrad = (double)radius / 2.0;
volume = (4.0 / 3.0) * M_PI * mrad * mrad * mrad;
mass = volume * density;
```

