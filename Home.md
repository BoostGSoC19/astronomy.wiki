Welcome to the astronomy wiki!


## Guidelines
It is important to maintain consistent design, look and feel.
Thus, below a few basic guidelines are listed.

First and foremost, make sure you are familiar with the official
[Boost Library Requirements and Guidelines](https://www.boost.org/development/requirements.html).

Second, strive for writing idiomatic C++11, clean and elegant code.

Maintain structure your source code files according to the following guidelines:

* Name files in a meaningful way.
* In the header, put `#include` guard based on header path and file name

    ```cpp
    #ifndef BOOST_ASTRONOMY_<DIR1>_<DIR2>_<FILE>_HPP
    #define BOOST_ASTRONOMY_<DIR1>_<DIR2>_<FILE>_HPP
    ...
    #endif
    ```
* Make sure each [header is self-contained](https://github.com/boostorg/gil/wiki/Include-Directives-Order), i.e. that they include all headers they need.
* All public headers should be placed in `boost/astronomy/` or `boost/astronomy/<component>/`.
* All non-public headers should be placed `boost/astronomy/detail` or `boost/astronomy/<component>/detail`.
* All public definitions should reside in scope of `namespace boost { namespace astronomy {...}}`.
* All non-public definitions should reside in scope of `namespace boost { namespace astronomy { namespace detail {...}}}`.
* Write your code to fit within **100** columns of text.
* Use [EditorConfig](https://editorconfig.org) for your editor and enable [.editorconfig](https://github.com/boostorg/gil/blob/develop/.editorconfig) to:
    * Indent with **4 spaces** and no tabs.
    * Trim any trailing whitespaces.
* Do not increases the indentation level within namespace.


[status/work-in-progress]: https://github.com/boostorg/gil/labels/status%2Fwork-in-progress
[refer]: https://help.github.com/articles/autolinked-references-and-urls/
[keywords]: https://help.github.com/articles/closing-issues-using-keywords/
[mention]: https://help.github.com/articles/basic-writing-and-formatting-syntax/#mentioning-people-and-teams
[squash and merge]: https://help.github.com/articles/merging-a-pull-request/
[create a merge commit]: https://help.github.com/articles/merging-a-pull-request/
