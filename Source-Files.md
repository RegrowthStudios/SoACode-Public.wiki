# Includes
The preferred layout of includes in in blocks based on location and then within blocks (except the first) an alphabetical ordering.
```c++
#include "stdafx.h"
#include "HeaderForMyFileIfItExists.h"

#include <systemfiles>
#include <standardfiles.h>

#include <ThirdParty/dependencies.h>
#include <ExternalProjectReferences.h>

#include "MyProjectFiles.h"
```