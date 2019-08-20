![](https://i.imgur.com/TzVLBh3.png)

So you want to add a command to BPE yourself and CustomCommands won't cut it?

## Requirements
You need the following to create a custom command:
<details>
 <summary>Skills:</summary>

 - Basic to advanced C# knowledge
 - A understanding of the BP methods _(SvEntity.Send for example)_
</details>
<details>
 <summary>Tools:</summary>

 - Visual Studio IDE _(preferably edition 2019)_
 - [UniversalUnityHooks](https://github.com/DeathByKorea/UniversalUnityHooks)
</details>

___

<details>
 <summary>1. Clone or download the development branch. (Expand for screenshot.) Cloning the repository is highly recommended but for simplicity we're just going to download it this time. Cloning a repository gives you many benefits thus cloning should always be used over downloading.</summary>

![](https://i.imgur.com/u63h3Yg.png)
</details>

2. Open the solution in Visual Studio IDE.

3. If needed direct references to correct path. _(**Should** not be needed)_
<details>
 <summary>

4. Add a new class to ``Chat/Commands/Everyone`` or ``Admins``. Prefix the class name with ``CC_`` to help distinguish it from official commands. _(This does not do anything apart from having a nice structure. Expand for example screenshot.)_</summary>

![](https://i.imgur.com/OXaLUkg.png)
</details>

<details>
 <summary>

5. Change namespace to ``BP_Essentials.Commands``, and add a Run method with the arguments ``SvPlayer player`` and ``string message``. (Public, static and return type is void.) _(Expand for example.)_</summary>

```CSharp
using System;

namespace BP_Essentials.Commands
{
    class CC_HelloWorld
    {
        public static void Run(SvPlayer player, string message)
        {
            var args = GetArgument.Run(1, false, true, message);
            player.Send(SvSendType.Self, Channel.Unsequenced, ClPacket.GameMessage, $"Hello world! Arguments: {args}");
        }
    }
}

```
</details>
<details>
 <summary>

6. Add a new command object in the config file. _(Field ``CommandName`` must be exactly the same as the class name. Expand for example)_</summary>

```JSON
{
    "CommandName": "CC_HelloWorld",
    "Commands": [
       "helloworld",
       "heyworld"
    ],
    "ExecutableBy": "everyone",
    "Disabled": false
}
```
</details>

7. Now any of the commands you defined in the config command object will invoke your ``Run`` method. Make sure to build the DLL and move it to the ``Plugins/`` folder to inject it correctly. You must run ``UniversalUnityHooks.exe`` at least once.