**How do I execute PASM code?**

PASM (Opposed to other interpreted scripting languages) is extremely straight forward to setup and configure, use the steps below to get started using PASM.

First you'll have to reference the PashLang .dll file with your project/solution.


***Import PASM***

```C#
using PASM;
```


***Create an engine for us to use***

```C#
Engine engine = new engine();
```


***Import a Standard library (Optional)***

```C#
engine.ReferenceLibrary(typeof(Standard));
```
Libraries in PASM just need to have ```public static``` methods to work.
You can use this Standard class as an example.
```C#
public class Standard
{
    public static void cout_num(byte[] m)
    {
        object num = null;
        if (m.Length == 2) num = BitConverter.ToInt16(m, 0);
        else if (m.Length == 4) num = BitConverter.ToInt32(m, 0);
        else if (m.Length == 8) num = BitConverter.ToInt64(m, 0);
        Console.WriteLine(num);
    }
}
```


***Allocate memory for the engine to use***

One of PASM's awesome features is being fully memory encapsulated, meaning we specify how much memory it's allowed to use.

Note;
- We set the maximum amount of memory it can use in bytes, so for example if we wanted to allocate a MB of RAM we would use (1 * 1000 * 1000).
- The SpecifyMemory method is disabled after execution time...

```C#
engine.SpecifyMemory(1000); // Allocated 1k of memory to the PASM engine.
```


***Load our code into the PASM engine***
```C#
engine.Load(PASMCode);
```
If you want to test out PASM, you can run this code on 4 bytes of ram.
```
im Standard
set 0 INT16 668
set 0 QMATH 2 0+0
set 1 INT16 1
set 0 QMATH 2 0+1
caleb Standard cout_num 0
```


***Execute the code we just loaded***
```C#
engine.Execute();
```

Bravo! You've executed your first PASM script!