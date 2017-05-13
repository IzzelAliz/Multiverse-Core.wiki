#安装
<table width="100%"><tr><td><h3><center>
安装 -> [[基础|Basics]] -> [[权限|Permissions]] -> [[其他?|Others?]]
</center></h3></td></tr></table>

欢迎. 我们很高兴你能来到我们谦虚的小wiki. 这是一个 _非常_ 简短的安装说明, 没有太多需要做的!

英语教程 [点这里](http://www.youtube.com/watch?v=CN0MA_TykSk) - 感谢 Koz4Christ

西班牙语教程 [点这里](http://www.youtube.com/watch?v=VJYISGaFuCw) - thanks to LastWishSpain

##前置
有不少事情需要在安装 Multiverse 前确认.

###必须
依赖于你运行的 CraftBukkit 版本, 你需要选择 Multiverse 的版本. 查看下面的表格:

<center><table>
<tr><th>CraftBukkit Version</th><th>Multiverse Version</th></tr>
<tr><td>1.8.1-1337</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/20-2-1-b326/">2.1</a></td></tr>
<tr><td>1.0.1-R1</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/21-2-2-ab/">2.2</a></td></tr>
<tr><td>1.1-R3</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/22-2-3-ab/">2.3</a></td></tr>
<tr><td>1.1-R4</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/22-2-3-ab/">2.3</a></td></tr>
<tr><td>1.1-R5-SNAPSHOT</td><td><a href="http://ci.onarandombox.com/job/Multiverse-Core/">2.4-DEV</a></td></tr>
</table></center>

你可以在控制台(或游戏中)输入 `version` (或者 `/version`) 来查看版本. 你会看到像这样的信息:

```none
...
XX:XX:XX [INFO] This server is running Craftbukkit version git-Bukkit-1.1-R1-b1818jnks (MC: 1.1) (Implementing API version 1.1-R1)
...
```

在第一行附近找, 在最后你会看见 `Implementing API version 1.1-R1`, 这告诉了你你在运行的 Bukkit 版本.如果你 _只_ 看见了 `1.1-R1`, 你就在使用 **正式版**. 如果你看见了 `1.1-R1-SNAPSHOT`, 你就在使用 **开发板** 的构建. 这就是你的 CraftBukkit 版本, 在上面的表格找到它.

---

###可选:
我们非常建议你添加一个权限管理插件. 所有的测试使用 [PermissionsBukkit](http://dev.bukkit.org/server-mods/permbukkit/), 但是你可以使用任何实现了 SuperPerms API 的权限插件. 这是一个列表:

 - [bPerms](http://dev.bukkit.org/server-mods/bpermissions/)
 - [GroupManager](http://dev.bukkit.org/server-mods/groupmanager/)
 - [PermissionsBukkit](http://dev.bukkit.org/server-mods/permbukkit/)
 - [PEX](http://dev.bukkit.org/server-mods/permissionsex/)
 - [Privileges](http://dev.bukkit.org/server-mods/privileges/)

这个教程 (右边) 会教你设置权限,  [点这里](permissions).
## 步骤 1
下载jar.
下载 Multiverse-Core JAR 从 [发布页面](http://dev.bukkit.org/server-mods/multiverse-core/files/) 或者构建一个DEV版本 [Multiverse 2 Jenkins](http://ci.onarandombox.com/job/Multiverse-Core/)

ZIP压缩包是不可以的. Multiverse-Core (和其他 MV 插件) 会在 __第一次启动__ 创建配置文件.

__*可选:__ 安装 [Multiverse-Portals](http://dev.bukkit.org/server-mods/multiverse-portals/files/) 或 [Multiverse-NetherPortals](http://dev.bukkit.org/server-mods/multiverse-netherportals/files/) 插件!

像这样把它放进你的文件夹:
[[https://ooo.0o0.ooo/2017/05/13/5916c4eb0b95d.png]]

---

## 步骤 2
打开你的服务器. 就是这样. 很严肃.
<table width="100%"><tr><td><h3><center>
安装 -> [[基础|Basics]] -> [[权限|Permissions]] -> [[其他?|Others?]]
</center></h3></td></tr></table>