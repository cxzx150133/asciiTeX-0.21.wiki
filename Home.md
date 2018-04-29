Welcome to the asciiTeX-0.21 wiki!
# asciiTeX
asciiTeX is an ASCII equation renderer released under the terms of the GNU General Public License. The program can generate ASCII-art representations of mathematical equations. You can use asciiTeX to quickly insert equations in e.g. e-mails or comments in your source-code. The syntax is similar to LaTex. The asciiTeX project is a fork of eqascii, providing new features and many bug fixes to the original program.
## Features
* A graphical user interface written in GTK
* Renders mathematical equations in plain ASCII, simply copy/paste the result to where you need it
* Syntax similar to LaTeX
* A command line version is available, which accepts input from files or directly from the command line
* Runs on Linux and Windows and presumably on anything with a decent gcc compiler
## Showcase
Before going into the gory details of where to obtain asciiTeX and asciiTeX operation, here are some examples of asciiTeX output.

asciiTeX does matrices,
```
 _         _  
| x     x   | 
|  11    12 | 
|           | 
| x     x   | 
|_ 21    22_| 
```
and things like this,
```
         /   1                       
         | -----  + 12      -120  
```
, and
```
  _                 _                                                 
 /  W  np          /  W                     n0                        
 |    -----dx  =   |    -------------------------------------------dx =
_/  0 n + p       _/  0     / E0(x - x0) \       /    E0(x - x0)\     
                        exp | ---------- | + exp |  - ----------|     
                            \     kT     /       \        kT    /     
                                                                      
              _                               _                       
             |         /      _          _  \  |                      
        n0kT |         |     | E0(x - x0) | |  |x = W      n0kT       
        ---- |  arctan | exp | ---------- | |  |         ~ ---- pi    
         E0  |_        \     |_    kT    _| / _|x = 0       E0        
```
, etc.
[Download](https://sourceforge.net/projects/asciitex/files/)
## Install
### Compile from source (all systems)
To compile and install the program run 
./configure 
make 
make install 

This installs both the commandline utility aswell as the graphical user interface. If you do not wish to install the graphical user interface you can configure with the option --disable-gtk
### Windows
An installer is available which installs the graphical version of the program.
## Usage
### asciiTeX_gui
Here are some screens:

![](http://asciitex.sourceforge.net/Screenshot-asciiTeX_gui.png)
![](http://asciitex.sourceforge.net/Screenshot-asciiTeX_gui-1.png)
![](http://asciitex.sourceforge.net/Screenshot-asciiTeX_gui-2.png)

---
[see more](http://asciitex.sourceforge.net/)