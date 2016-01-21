![PASM](https://raw.githubusercontent.com/McSwaggens/PashLang/master/PASM_purple.png)

PASM is the only interpreted part of the PashLang project.
It is incredibly simple in practice, every line of code does one small operation at a time.
The language is deeply tied with the engines allocated memory (RAM) so writing code in it may require knowledge of how memory is stored.
PASM is able to call back to the host process (Host of the engine) to either get input or output some given information, but will require the host to reference a library for that to happen.
The Code is represented in these commands below;

[set](https://github.com/McSwaggens/PashLang/wiki/set)

[mov](https://github.com/McSwaggens/PashLang/wiki/mov)

callib

[ret](https://github.com/McSwaggens/PashLang/wiki/ret)

call

if

im

pt
