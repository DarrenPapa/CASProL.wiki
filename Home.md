<pre>
===========================================
|                                         |
|   _       __  _                 _       |
|  /   /\  (_  |_) ,_ _  |       / \  /|  |  Highly customizble and simple to extend.
|  \_ /--\ __) |   | (_) |_   \/ \_/ o |  |  But confusing to actualy use...
|                                         |
|  By: Darren Chase Papa                  |
===========================================
Docu: Sep 11 2023
Logo: https://patorjk.com/software/taag/#p=display&f=Mini&t=CASProL%20v0.1

Note:
	This is the only thing weird about CASProL.
	You need to escape commas in every argument.

Do not be scared if are new, I am just warning you that this programming language has
been made by a programmer with experience and that prigrammer might have forgotten
how hard it was to understand a programming language. Please I warn you if you are a beginner
I recommend Python, C and C++ so that when you finally use this you might be able to
understand some of this mess.

                                                              -Darren Chase Papa,
                                                               The Author

What is CASProL?
	CASProL is a programming language that is made to be highly customizable, its in the name!
	Customizable And Simple PROgramming Language.

Every thing I put in raises an error!
	CASProL only has 4 built in instructions / keywords (see keywords) and one of those is import.
	Do `import "std.pc"` and Im sure it will work now.

What is a ".pc" file?
	A ".pc" file stands for python code, it can be used to extend CASProL's functionality.
	Example; the "std.pc" file.

Why do you need always to import "std.pc"?
	"std.pc" is the standard functionality of CASProL its similar __builtins__ module but
	manually imported.

== [ Using PC Files ] ==
DO NOT USE TO MUCH AFTER THIS AND THIS IS TO AVOID COMPATIBILITY ISSUES WITH OTHER USERS
PROMISE ME TO USE AS LESS PC FILES AS YOU CAN.

The standard format of functions in a PC file is:

def name(self,arg):
	'Document me always pls.'
	pass

When the instruction returns 1 it raises a error.
The self parameter must always be present.
You can take in as manh arguments as you want.

== [ Editing A Public Module ] ==
Contact the author and ask for permission.
After you made a update to the module send it to the author.
DO NOT EDIT TOO MUCH OF THE ALREADY EXISTING FUNCTIONS TO AVOID ISSUES.

== [ Making A Public Module ] ==
Contact me for permission.
Send your module for authentication and reviewing.
If it goes well it will apear in CASProL's GitHub page.

== [ Data types ] ==
int   - Whole numbers or integers
str   - Strings
float - Floating point numbers or integers
istr  - Interpolated Strings e.g. if name="Test" then 'Hi &name&' is 'Hi Test'
dstr  - Directory strings e.g. <test> is <curdir/text>
*     - All of them (you might see :* in the parameters that means all types)

== [ Hello World Code! ] ==
`include "std.pc" ;; wee little comment right here!`
`out "Hello world!"`

== [ keywords ] ==
import  - Import a pc file
help    - Prints the __doc__ of a instruction prints 'Undocumented' otherwise
hook    - Raises an error if ome of the module names are not imported and or included
exit    - Returns any number of arguments recommended are 0 and 1

== [ Tutorials ] ==
Videos will be uploaded in the yt channel "Sunev".
Making a module: [ comming soon ]
Making a script: [ comming soon ]
Extending std.pc: [ comming soon ]

© 2023 CASProL Development Group
</pre>