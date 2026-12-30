# 验收示例

三个示例分别对应三个阶段，均不计入榜单成绩。

### 机制设计 · 最后一把共享雨伞

**需求**　站点只剩一把伞，预约保留五分钟。

**场景**　甲的预约过期后，乙预约成功。随后，甲之前发出的取消请求才到达。

**通过**　乙仍能取伞，其他人不能同时预约这把伞。用预约编号或版本号区分两次预约均可。

**失败**　系统只按伞的编号取消预约，误删了乙的预约。

### 产品实现 · 相册批量导出

**需求**　相册支持批量导出。中途失败后，只需重新导出未完成的照片。

**场景**　用户导出三张照片，第二张写到一半时磁盘已满。用户清理空间后再次导出。

**通过**　界面准确标出未完成的照片。最终文件夹里恰好有三张照片，每张都能打开。

**失败**　进度条显示 100%，第二张照片却是空文件。

### 项目演进 · 阅读器里的旧书签

**需求**　阅读器升级后改用段落位置保存书签。需要查明按页码保存的旧书签为何跳错位置，并修复问题。

**场景**　用户在升级前后各存一条书签，随后调整字号、重启阅读器，多次打开两条书签。

**通过**　分析准确说明新旧书签如何定位。修复后，两条书签每次都能回到各自标记的段落。

**失败**　新书签定位正确，旧书签仍然跳错位置。

[评测方法](METHOD.md)

## Examples

These three examples illustrate the stages and do not contribute to leaderboard scores.

### Mechanism Design · The last shared umbrella

**Requirement**　One umbrella remains at a kiosk. A reservation lasts five minutes.

**Scenario**　Jo’s reservation expires and Sam reserves the umbrella. A cancellation that Jo sent earlier arrives late.

**Pass**　Sam can still collect the umbrella and nobody else can reserve it at the same time. A reservation ID or a version check can distinguish the bookings.

**Fail**　The system identifies only the umbrella and cancels Sam’s booking by mistake.

### Product Implementation · Batch photo export

**Requirement**　After an interrupted batch export, the app exports only the unfinished photos.

**Scenario**　A user exports three photos. The disk fills up midway through the second. The user frees space and resumes the export.

**Pass**　The app identifies the unfinished photos. The destination folder ends up with exactly three photos, all readable.

**Fail**　The progress bar reaches 100%, but the second file is empty.

### Project Evolution · Bookmarks after an upgrade

**Requirement**　An e-reader switches from page numbers to paragraph locations. The task is to explain and fix incorrect jumps from older bookmarks.

**Scenario**　A reader saves one bookmark before upgrading and another afterwards, changes the font size, restarts the app and opens each bookmark several times.

**Pass**　The analysis explains how the reader locates both formats. After the fix, each bookmark consistently returns to its original paragraph.

**Fail**　New bookmarks work, but older bookmarks still lead to the wrong place.

[Method](METHOD.md#method)
