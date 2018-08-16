# File Structure

We require that header files follow a specific convention, which is specified by the Visual Assist macro-compatible format below:

```c++
//
// $FILE_BASE$.$FILE_EXT$
// Vorb Engine
//
// Created by CREATORS_NAME on $DAY$ $MONTHNAME$ $YEAR$
// Copyright $YEAR$ Regrowth Studios
// MIT License
//

/*! \file $FILE_BASE$.$FILE_EXT$
 * @brief $end$
 *
 *
 */

#pragma once

#ifndef Vorb_$FILE_BASE$_$FILE_EXT$__
//! @cond DOXY_SHOW_HEADER_GUARDS
#define Vorb_$FILE_BASE$_$FILE_EXT$__
//! @endcond

#ifndef VORB_USING_PCH
#include "types.h"
#endif // !VORB_USING_PCH

$selected$

#endif // !Vorb_$FILE_BASE$_$FILE_EXT$__

```

Any inclusions that are also in the stdafx.h header should be put inside the VORB_USING_PCH conditional block. Do **NOT** include stdafx.h in header files. Further, where possible use forward declarations in preference to includes.

If possible, provide an example usage of the file and place the a comment block after the include guards that follows this format:
```c++
/*! \example "TITLE"
 * 
 * EXAMPLE_SUMMARY
 * \include EXAMPLE_FILE
 */
```

# Namespacing

In Vorb all declarations are placed in a namespace, ideally one per file. Namespaces are given an alias where possible:

```c++
namespace vorb {
    namespace graphics {
        // Some graphics code declarations here.
    }
}
namespace vg = vorb::graphics;
```