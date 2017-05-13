首先，我们很抱歉你在这里。我们尽可能的做了尽量多的测试，但是依然还有bug存在。

**请确认你阅读了下面全部的wiki来保证你的问题是一个bug而不是一个对于插件如何使用的问题。**

你也可以在IRC 上的 #multiverse 的 irc.esper.net询问我们- 如果我们确定你的问题确实是一个bug，我们可以帮助你修复它。 (在http://www.esper.net/publicirc.php上告诉我们。只需要输入一个昵称和`#multiverse`频道。

不符合以下规定的Bug汇报可能会被链接到这个界面，然后**我们在你提供以下所有信息之前可能不会帮助你。**
## Sample Bug Report
## Bug提交样板
### (feel free to copy the lines below this to start your own bug report!)
### 自由的复制以下的内容然后开始你的汇报！
### Problem
### 问题
Hello,
I'm having some trouble getting X, Y, and Z to work with Multiverse-Core. I'm doing A and I expect to see B, but instead I get C.
你好，
我在让X,Y和Z与Multiverse-Core一起使用时产生了一些问题。我正在做A然后我希望看到B，但是我却得到了C。
### Simple Steps to reproduce
### 复制的简单方法

* First I type: `/mv create stuff`
* 首先我输入`/mv create stuff`
* Then, I create a nether portal using obsidian and lighting it with a flint and steel
* 然后我用黑曜石和打火石创建了一个下界传送门
* I then walk through the portal
* 然后我走过了传送门
* Now I'm dead, when I use `/mv spawn` I see a stack trace
* 现在我死了，当我使用`/mv spawn`时我看到了一个栈堆

### Link generated from `/mv version -g` 
https://gist.github.com/FernFerret/e5c6c7864b2c0c1060d4
### `/mv version -g` 生成的链接
https://gist.github.com/FernFerret/e5c6c7864b2c0c1060d4

_**NOTE:** If you cannot use `/mv version -g` then you most likely have an outdated version of Craftbukkit or another plugin is erroring before Multiverse. Please get this resolved before posting a bug report._
_**注意:** 如果你不能使用`/mv version -g`那么你很可能使用了Craftbukkit的过期版本或在Multiverse产生错误之前有另外的插件发生错误。请在这个问题解决后发布bug汇报
### Startup log (Code formatted with 4 spaces)
### 启动服务器的log文本（格式为有4个空格的代码）
    151 recipes
    16 achievements
    08:23:39 [INFO] Starting minecraft server version Beta 1.7.3
    08:23:39 [INFO] Loading properties
    08:23:39 [INFO] Starting Minecraft server on *:25565
    08:23:39 [INFO] This server is running Craftbukkit version git-Bukkit-0.0.0-985-g2cc4221-b1064jnks (MC: 1.7.3)
    08:23:40 [INFO] CleanroomGenerator version 0.0.4 is enabled!
    08:23:40 [INFO] Preparing level "world"
    08:23:40 [INFO] Preparing start region for level 0 (Seed: -8770177622278397413)
    08:23:41 [INFO] Preparing start region for level 1 (Seed: 8845916545199586327)
    08:23:41 [INFO] Preparing spawn area: 36%
    08:23:41 [INFO] [GiveTo] v0.7 enabled (loaded items: 233)
    08:23:41 [INFO] [Multiverse-Core] - Version 2.0-UNKNOWN Enabled - By Rigby and fernferret
    08:23:41 [INFO] [AllPay] - Version 1.0.3 - using only an item based economy for Multiverse-Core v2.0-UNKNOWN
    08:23:41 [INFO] [Multiverse-Core] - Multiverse Config -- Loaded
    08:23:41 [INFO] [Multiverse-Core] - World Config -- Loaded
    08:23:41 [INFO] [Multiverse-Core] Loading World & Settings - 'world' - NORMAL
    08:23:41 [INFO] Preparing start region for level 2 (Seed: -8770709337959716933)
    08:23:42 [INFO] [Multiverse-Core] Loading World & Settings - 'sky' - SKYLANDS
    08:23:42 [INFO] Preparing start region for level 3 (Seed: -8835165113293168935)
    08:23:42 [INFO] [Multiverse-Core] Loading World & Settings - 'test' - NORMAL
    08:23:42 [INFO] [Multiverse-Core] Loading World & Settings - 'world_nether' - NETHER
    08:23:42 [INFO] Preparing start region for level 4 (Seed: -8671450110128338170)
    08:23:43 [INFO] [Multiverse-Core] Loading World & Settings - 'test_nether' - NETHER
    08:23:43 [INFO] [Multiverse-Core] 5 - World(s) loaded.
    08:23:43 [INFO] [MultiVerse-Portals] - Version 2.0-UNKNOWN Enabled - By Rigby and fernferret
    08:23:43 [INFO] [MultiVerse-Portals]  8 - Portals(s) loaded
    08:23:43 [WARNING] [Multiverse-Core] Portal huge has an invalid DESTINATION!
    08:23:43 [WARNING] [Multiverse-Core] Portal test has an invalid DESTINATION!
    08:23:43 [INFO] PermissionsBukkit v1.1 is now enabled
    08:23:43 [INFO] [WolfPound] - Version 1.0.3 Enabled
    08:23:43 [INFO] [AllPay] - Version 1.0.3 - using only an item based economy for WolfPound v1.0.3
    08:23:43 [INFO] Server permissions file permissions.yml is empty, ignoring it
    08:23:43 [INFO] Done (0.329s)! For help, type "help" or "?"

### Any other relevant files:
### 其他有关联的文本
Here is my permissions file for PermissionsBukkit:
这里是我PermissionsBukkit的权限文本：

    users:
        fernferret:
            groups: []
    groups:
        default:
            permissions:
                permissions.build: false
        admin:
            permissions:
                '*': true
                multiverse.exempt.*: false
                permissions.*: true
            inheritance:
        user:
            permissions:
                multiverse.access.world_nether: false
                multiverse.core.confirm: true
                multiverse.core.tp.*: true
                multiverse.portal.access.*: false
                multiverse.portal.access.dirt: false
                multiverse.portal.debug: true
                multiverse.portal.list: true
                permissions.build: true
            worlds:
                creative:
                    coolplugin.item: true
            inheritance:
            - default
    messages:
        build: '&cYou do not have permission to build here.'