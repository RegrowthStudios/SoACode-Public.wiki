### Visual Assist Free Trial
(Highly Recommend)
http://www.wholetomato.com/downloads/downloadTrial.asp

# Visual Studio Shortcuts

+ `F12` Go to declaration
+ `Ctrl + L` Cut line
+ `F5` Run
+ `Ctrl + A` Select All
+ `Ctrl + F5` Run without debugger
+ `Ctrl + F` Search
+ `Ctrl + H` Search and replace
+ `Ctrl + M + O` Collapse all.
+ `Ctrl + M + L` Collapse/Expand all.
+ `Ctrl + M + P` Expand all and disable outlining.
+ `Ctrl + M + M` Collapse/expand the current section.

# Visual Assist Shortcuts
+ `Alt + Shift + R` Rename
+ `Alt + Shift + F` Find References

### Helpful Visual Assist Snippets

To use a custom snippet, first create it with VASSISTX->Insert VA Snippet->Edit Va Snippets. Give it a name and a shortcut. If the snippet contains a $selected$ field, then to insert it you simply highlight the code you want to surround with your snippet, then right click and click the surround with tab. You should then see your snippet. If there is no $selected$ field, then to insert the snippet anywhere in your code just type the shortcut and intellisense will auto-complete it for you. Press enter and the snippet will be pasted!

**Seed of Andromeda Header (Shortcut: soah)**

    //
    // $FILE_BASE$.$FILE_EXT$
    // Seed of Andromeda
    //
    // Created by Cristian Zaloj on $DAY$ $MONTHNAME$ $YEAR$
    // Copyright 2014 Regrowth Studios
    // All Rights Reserved
    //
    // Summary:
    // $end$
    //
    
    #pragma once
    
    #ifndef $FILE_BASE$_$FILE_EXT$__
    #define $FILE_BASE$_$FILE_EXT$__
    
    $selected$
    
    #endif // !$FILE_BASE$_$FILE_EXT$__
    
