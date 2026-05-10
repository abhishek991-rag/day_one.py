1. Python Installation
Official Python vs Anaconda – The Real Difference
Aspect	Official Python	Anaconda
What you get	Minimal – just the interpreter + standard library (~20 MB)	Full distribution: Python + 250+ pre‑installed packages (NumPy, Pandas, Jupyter, etc.) + Conda package manager (~3 GB)
Package manager	pip (installs from PyPI)	conda (installs binaries from Anaconda repository) + pip also works
Environment management	venv (built‑in)	conda create --name myenv
Best for	General software development (web backends, automation, tools)	Data science, machine learning, scientific computing
Backend development	✅ Recommended – lighter, simpler, no extra bloat	⚠️ Overkill – but works if you already have it
Deep detail: Anaconda’s real strength is binary compatibility – it pre‑compiles C extensions (e.g., NumPy) so you don’t need a C compiler on Windows. Official Python + pip may require a compiler for some packages, but for backend work (Flask, FastAPI, SQLAlchemy), you rarely need C extensions.

 Use Official Python.

Adding Python to PATH – What Actually Happens
PATH is an environment variable – a list of directories where your operating system looks for executable programs.

When you type python in terminal, the system searches each directory in PATH (in order) for python.exe (Windows) or python (Linux/Mac).

Why you need it: Without Python in PATH, you’d have to type the full path every time:
C:\Users\You\AppData\Local\Programs\Python\Python312\python.exe script.py

How to verify (after installation):

Windows: Open Command Prompt, type where python

Mac/Linux: which python or which python3

What if it’s missing?

Windows reinstall: Run installer again, click “Modify” → check “Add Python to environment variables”

Manual addition: System Properties → Environment Variables → add C:\Python312 and C:\Python312\Scripts

2. Terminal / Command Line Basics – Deeper Than ”cd” and ”ls”
The Shell – Your Backend Developer’s Best Friend
As a backend developer, you’ll live in the terminal (SSH into servers, run scripts, manage processes). Master these:

Command	Windows (cmd)	Mac/Linux (bash/zsh)	What it does
List files	dir	ls -la	Show all files (including hidden) with details
Change directory	cd folder	cd folder	Move into folder
Go up one level	cd ..	cd ..	Parent directory
Go home	cd %USERPROFILE%	cd ~	User’s home
Clear screen	cls	clear or Ctrl+L	Clear terminal
Show current path	cd (no args)	pwd	Print working directory
Create directory	mkdir name	mkdir name	–
Remove file	del file	rm file	–
Remove directory	rmdir folder (empty) or rmdir /s folder (with contents)	rm -rf folder	Be careful – no undo
Pro tip for backend: Learn grep (Linux/Mac) or findstr (Windows) – search within files. You’ll use this to scan logs.

Running Python Scripts – The python Command
When you type python script.py, this happens:

The shell finds the Python interpreter via PATH

Python opens script.py, reads it

Python compiles it to bytecode (.pyc – stored in __pycache__ folder next time)

The Python virtual machine executes the bytecode

What about python3 vs python?

On Linux/Mac, python may point to Python 2 (old). Use python3 for Python 3.

On Windows, python typically is Python 3.

Shebang line (for Unix scripts):

python
#!/usr/bin/env python3
This tells the system which interpreter to use when the script is made executable (chmod +x script.py and run ./script.py).

3. pip Package Manager – Deep Mechanics
Where pip Installs Packages
Global install (without virtual environment):

Windows: C:\Python312\Lib\site-packages\

Mac/Linux: /usr/local/lib/python3.x/site-packages/

User install (pip install --user):

Windows: %APPDATA%\Python\Python312\site-packages

Mac/Linux: ~/.local/lib/python3.x/site-packages/

Why virtual environments?
Different projects need different package versions. Without isolation, pip install flask will overwrite the global version – possibly breaking other projects.

pip list vs pip freeze
Command	Output format	Use case
pip list	Plain list with columns	Quick overview
pip freeze	package==version format	Save to requirements.txt (pip freeze > requirements.txt)
Example:

bash
$ pip list
Package    Version
---------- -------
click      8.1.7
Flask      2.3.3

$ pip freeze
click==8.1.7
Flask==2.3.3
pip uninstall – What It Removes
Uninstalling removes the package directory from site-packages. But dependencies installed alongside are not automatically removed unless you use pip uninstall package --yes and also manually remove its dependents.

Deep detail: pip does not have a built‑in “autoremove”. For that, you need a dependency resolver like pip-tools or poetry.

4. Python REPL – The Interactive Shell (Under the Hood)
What REPL Stands For
Read – Eval – Print – Loop

Read: Python reads your input as a string

Eval: Parses, compiles, and executes the code

Print: Prints the result (if not None)

Loop: Goes back to >>>

Entering and Exiting
Method	Works on
exit()	All (but may ask confirmation)
quit()	Same as exit
Ctrl+Z then Enter	Windows
Ctrl+D	Mac/Linux
import sys; sys.exit()	Programmatic
Evaluating Expressions – What Actually Prints
In REPL, any expression that returns a value (and isn’t None) is printed automatically.

python
>>> 2 + 2
4
>>> def foo(): return 42
...
>>> foo()          # prints 42
42
>>> print("hi")    # prints "hi" AND returns None (so REPL prints nothing after)
hi
In a script, nothing prints unless you explicitly call print().

Multi‑line Statements in REPL
After typing if True: and pressing Enter, REPL indents automatically. End the block with an empty line.

python
>>> for i in range(3):
...     print(i)
...
0
1
2
Special Underscore Variable _
The last printed result is stored in _ (in REPL only).

python
>>> 5 * 5
25
>>> _ + 1
26
5. First Program: print("Hello World") – What Actually Happens
print() Function – Internal Mechanics
print() writes to sys.stdout (standard output, usually the terminal)

It converts each argument to string (via str()) and writes them with separators ( by default) and end (\n by default)

Signature:

python
print(*objects, sep=' ', end='\n', file=sys.stdout, flush=False)
Examples:

python
print("Hello", "World")           # Hello World
print("Hello", "World", sep="---") # Hello---World
print("No newline", end="")        # Doesn't add newline at end
Why backend developers care: Later you’ll replace print() with logging – print goes to the console, but logs can go to files, external systems, etc. For debugging a server, you can’t print to a user’s browser – you need to return HTTP responses.

6. Comments – Deep Dive
Single‑line #
Everything after # is ignored by the interpreter. Use it to explain why, not what.

Bad:

python
x = x + 1  # increment x by 1   (the code already says that)
Good:

python
x = x + 1  # edge case: reset counter after overflow
Multi‑line “comments” – The Triple Quote Gotcha
Triple quotes (""" ... """ or ''' ... ''') create string literals that are ignored if not assigned to a variable. They are NOT true multi‑line comments, but can be used as such.

python
"""
This is a string literal.
It does nothing, so acts as a comment.
"""
But beware: If you place a triple‑quoted string at the start of a function or class, it becomes a docstring (stored in __doc__ and shown by help()). That’s good, not a comment.

True multi‑line comment? Python doesn’t have one. Use multiple # lines.

Commenting out code
Use # at the beginning of each line. Most IDEs have a shortcut (VS Code: Ctrl+/).

Shebang + comments
The shebang (#!) is a special comment line that the Unix kernel interprets. It’s not ignored by the system, but Python sees it as a comment.

7. Built‑in help() – Interactive Documentation
How help() Works
help() without arguments opens the interactive help system (type quit to exit)

help(object) prints the docstring and a formatted view of the object’s methods

Deep detail: help uses the pydoc module. It reads:

The docstring of the object (obj.__doc__)

Lists of attributes and methods (gathered via dir())

Formats them with a pager (like less on Unix)

Example:

python
>>> help(str.upper)
Help on method_descriptor:

upper(self, /)
    Return a copy of the string converted to uppercase.
Useful help commands
help(modules) – list all available modules

help('modules') – same

help('topics') – list of help topics (e.g., help('if'))

8. dir() – Introspection Made Simple
dir() returns a list of names (attributes and methods) that the object responds to.

python
>>> dir("")
['__add__', '__class__', '__contains__', ... 'upper', 'zfill']
What you see:

Names with double underscores (__...__) are special methods (called "magic methods") that Python uses internally. For example, __add__ is called when you use +.

Regular methods like upper, lower, strip are what you’ll use daily.

Without arguments, dir() shows names in the current scope
python
>>> x = 5
>>> dir()
['__builtins__', '__doc__', '__name__', '__package__', 'x']
Why dir() is gold for backend development
When you’re working with an unfamiliar library or object, dir(obj) shows you what you can call. Combined with help(obj.method), you can explore APIs entirely from the REPL – no need to constantly read docs online.

9. IDE Setup – VS Code Deep Configuration for Backend Work
Essential VS Code Extensions (beyond Python)
Extension	Purpose
Python (Microsoft)	Linting, debugging, IntelliSense
Pylance (comes with Python)	Fast type checking
Python Debugger (formerly debugpy)	Step‑through debugging
REST Client	Test API endpoints directly from VS Code (great for backend)
GitLens	Better Git integration
Docker	For containerized backend services
Setting up the Linter (flake8 or pylint)
Install:

bash
pip install flake8
Configure VS Code:

Open a Python file

Ctrl+Shift+P → Preferences: Open Settings (JSON)

Add:

json
{
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.linting.flake8Args": ["--max-line-length=88"]
}
Now your code will be underlined with warnings (e.g., lines too long, unused imports).

Running and Debugging a Script
Run:

Click the Run triangle (top‑right) or press Ctrl+F5 (run without debugging) or F5 (with debugger)

Debugging:

Set breakpoints by clicking left of line number (red dot)

Press F5

Use the debug toolbar: Continue (F5), Step Over (F10), Step Into (F11), Stop (Shift+F5)

In the sidebar, watch variables, call stack, and breakpoints.
