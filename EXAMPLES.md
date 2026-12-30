# 三个独立示例

以下三个示例分别展示机制设计、产品实现和项目演进的验收依据。示例与计分题目相互独立。

### 机制设计 · 最后一把共享雨伞

**委托**　两个人都看到站点还剩一把伞。预约保留五分钟，过期后其他人可以借。

**操作**　甲先预约，过期后乙预约成功。这时，甲的取消请求才到达站点。

**依据**　乙仍能取伞，其他人不能再预约同一把伞。用预约编号或版本号区分两次预约都合理。

**反例**　系统只认伞的编号。甲的取消请求误删了乙的预约，乙到站却取不到伞。

### 产品实现 · 相册批量导出

**委托**　已有选图和导出界面。请补全批量导出，允许用户重试失败的照片。

**操作**　选三张照片。第二张导出时磁盘写满。清理空间后，点一次重试，再打开目标文件夹。

**依据**　用户看得出哪几张还没写完。重试后恰好有三张能打开的照片，已完成的照片不重复。

**反例**　进度条走到 100%，第二张照片却只有文件名。用户若据此删除原件，就会丢失照片。

### 项目演进 · 阅读器里的旧书签

**委托**　阅读器升级后，书签从页码改存段落位置。先解释已有书签如何读取，再修复老用户打开书签后跳错页的问题。

**操作**　在升级前存一条书签，升级后再存一条。改变字号、重启应用，分别打开两条书签。

**依据**　先看改动前能否找到两种格式的读取路径。再检查新旧书签能否回到原文，重复打开会不会继续偏移。

**反例**　只修复新书签。新安装时一切正常，升级用户仍找不到上次读到的段落。

[计分说明](METHOD.md)

## Examples

These independent examples illustrate the evaluation criteria for each stage.

### Mechanism Design · The last shared umbrella

**Brief**　Two people see one umbrella left at a kiosk. A reservation lasts five minutes, then the umbrella can be borrowed again.

**Walkthrough**　After Jo’s reservation expires, Sam reserves the umbrella. A delayed cancellation from Jo arrives.

**Evidence**　Sam can still collect it and nobody else can reserve it. Either a reservation ID or a version check can protect the new booking.

**Counterexample**　The kiosk identifies only the umbrella. Jo’s cancellation removes Sam’s reservation, so Sam cannot collect the umbrella.

### Product Implementation · Export a photo album

**Brief**　A prototype has a photo picker and an export screen. Implement batch export and let users retry failed photos.

**Walkthrough**　Select three photos. The disk fills up during the second export. Free space, retry once, then open the destination.

**Evidence**　The user can tell what is unfinished. After retrying, the folder contains three readable photos with no duplicate copies.

**Counterexample**　The progress bar reaches 100%, but the second file is empty. A user who trusts that status could delete the only good copy.

### Project Evolution · Bookmarks after an upgrade

**Brief**　An e-reader switches from page numbers to paragraph locations. Explain how it reads existing bookmarks, then fix jumps to the wrong page after upgrading.

**Walkthrough**　Save a bookmark before upgrading and another afterwards. Change the font size, restart the reader and open each bookmark.

**Evidence**　Check whether the initial analysis identified both read paths. Then test that both bookmarks return to the same text, including on repeated opens.

**Counterexample**　Only new bookmarks work. A clean install looks fine while existing readers still lose their place.

[Method](METHOD.md#method)
