# Development Policies

These policies define the standards to which we will develop the next generation ROS packages. The standards include things like:

- How to format code
- Prescribed change control process
- What artifacts a package should have (documentation, tests, CI)
- To what degree it should have unit test coverage

## Common Policies

Some of the Development Policies are common to all packages.

### Code Format

In order to achieve a consistent looking product we will all follow externally (if possible) defined style guidelines for each language. For other things like package layout or documentation layout we will need to come up with our own guidelines, drawing on current, popular styles in use now.

Additionally, where ever possible, developers should use integrated tools to allow them to check that these guidelines are followed in their editors. For example, everyone should have a PEP8 checker built into their editor to cut down on review iterations related to style.

Also where possible, packages should check style as part of their unit tests to help with the automated detection of style issues.

#### C

TBD

#### C++

We will target C++11, using new built-in C++11 features over Boost equivalents where ever possible.

We will use the Google C++ Style Guide:

http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml

```
Consider others?

Available clang-format styles:

- `LLVM` A style complying with the [LLVM coding standards](http://llvm.org/docs/CodingStandards.html)
- `Google` A style complying with [Google’s C++ style guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml)
- `Chromium` A style complying with [Chromium’s style guide](http://www.chromium.org/developers/coding-style)
- `Mozilla` A style complying with [Mozilla’s style guide](https://developer.mozilla.org/en-US/docs/Developer_Guide/Coding_Style)
- `WebKit` A style complying with [WebKit’s style guide](http://www.webkit.org/coding/coding-style.html)
```

Editors should use a tool like [clang-format](http://clang.llvm.org/docs/ClangFormat.html) which can be configured to use preexisting styles:

http://clang.llvm.org/docs/ClangFormatStyleOptions.html#configurable-format-style-options

And can be integrated into many existing editors:

- vim: http://clang.llvm.org/docs/ClangFormat.html#vim-integration
- emacs: http://clang.llvm.org/docs/ClangFormat.html#emacs-integration
- sublime text: https://llvm.org/svn/llvm-project/cfe/trunk/tools/clang-format/clang-format-sublime.py

#### Python

We will target Python 3 for our development with the intention of writing pure Python code in a Python 2.7 compatible way if possible.

We will use the PEP8 guidelines for code format:

http://legacy.python.org/dev/peps/pep-0008/

```
PEP8 you can optionally allow lines up to 100 characters, instead of 80, if the docstrings and comments stay under 76 but for example the standard Python library still requires 80 characters (effectively 79 characters).

Should we follow this or make a allowance for longer lines?
```

Tools like the `pep8` python package or the `flake8` Python package should be used in unit-test and/or editor integration for checking Python code style.

Integration with editors:

- vim: https://github.com/nvie/vim-flake8
- emacs: http://kwbeam.com/emacs-for-python-i.html
- Sublime Text: https://sublime.wbond.net/packages/SublimeLinter-flake8

#### Javascript

We will target Javascript 1.5, which seems to provide the best balance of support in browsers and languages (node.js) and new features.

We will use the airbnb Javascript Style guide:

https://github.com/airbnb/javascript

The above repository comes with a `jshintrc` file which allows the style to be enforced using `jshint`. Editor integration for `jshint` include `vim`, `emacs`, `Sublime Text`, and others:

http://www.jshint.com/install/

#### CMake

We will target CMake 2.8.12.2 `I guess?`.

Since there is not an existing CMake style guide we will define our own:

TBD

## Package Categories

The standards will apply differently to packages depending on their categorization. The categories are meant to give some expectation as to the quality of a package and allows us to be more strict or compliant with some packages and less so with others.

### Mission Critical

This category should be used for packages which are required for a reasonable ROS system in a production environment. That is to say that after you remove development tools, build tools, and introspection tools, these packages are still left over as requirements for a basic ROS system to run. However, just because you can conceive a system which does not need a particular package does not mean that it shouldn't be called 'Mission Critical', in fact the opposite is true. If we can imagine that any reasonable production scenario where a package would be used in some essential function, then that package should be considered for this category. However, packages which we consider essential to getting a robot up and running quickly, but is a generic solution to the problem should probably not start out as 'Mission Critical'.

For Example, the packages which provides in-process communication, interprocess communication, generated message runtime, and component lifecycle should probably all be considered 'Mission Critical'. However, a package which provides pose estimation (like `robot_pose_ekf`) is a generic solution something that most people need, but is often replaced with a domain specific solution in production, and a package like this should probably not start out as 'Mission Critical' but may upgrade to it at a later date, if it proves to be a solution that people want to use in their products.

Tools, like `rostopic`, generally do not fall into this category, but are not categorically excluded. For example, it may be the case the tool which launches and verifies a ROS graph (something like `roslaunch`) may need to be considered 'Mission Critical' for use in production systems.

#### Requirements

TBD