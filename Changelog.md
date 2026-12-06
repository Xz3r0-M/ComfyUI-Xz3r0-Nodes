# 更新日志 | Changelog

## 🎉 v2.10.0

> [!WARNING]
> 部分节点 (比如 `XResolution` 和 `XImageResize`) 界面中的功能布局有所调整, 需要手动对工作流中已有的节点进行重新加载 (Recreate node - 重建节点) 否则数据会出错
>  
> The functional layout of some node (e.g. `XResolution` and `XImageResize`) interfaces has been adjusted. You need to manually reload(Recreate node) existing nodes in the workflow; otherwise, data errors will occur

<details>

### 1. 🛠️ 增强 `XMediaListGet` 媒体批量列表节点
`♾️ Xz3r0/XDataHub`
- 移除 分页 功能
    - 分页与分组有使用逻辑上的冲突
- 新增 分组 功能
    - 可以把列表里的文件分进不同的组
    - 点「创建分组」按钮，把选中的、还没分组的文件放进一个新组
    - 也可以把文件直接拖到某个组的组头上，放进那个组
    - 组里最后一个文件被移除时，这个组会自动取消分组
- 组头
    - 箭头：收起 / 展开组内文件
    - 序列号
    - 名称：双击可以直接改名
    - 颜色：14 种可选（不含红色）
    - 设置按钮：改名、换色、解散分组、连同组内文件一起移除
    - 按住组头拖动可以整组一起移动
    - 单击组头：让 ✔ ✖ ⇄ 只作用于这一组，再点一下取消
- ✔ ✖ ⇄ 的作用范围有三档
    - 未分组 / 全部 / 已分组
    - 当前档位会保存在工作流中
- 新增 列表内拖拽
    - 按住文件上下拖动可以调整顺序
    - 文件可以在组之间拖动，拖出组就回到未分组
- 新增 图片名称 / 视频名称 / 音频名称 三个输出端口
    - 将列表内已启用的文件名输出给 `XListToPipe` 节点的名称端口

### 2. 🛠️ 增强 `XLoraGet` LoRA 加载节点
`♾️ Xz3r0/XDataHub`
- 新增 分组 功能
    - 组头、✔ ✖ ⇄ 范围档位与 `XMediaListGet` 完全一致
- 新增 列表内拖拽
    - 按住 LoRA 卡片上下拖动可以调整加载顺序
- 新增 触发词快捷复制
    - 点触发词胶囊右端的图标，复制这个词
- 悬停预览支持视频封面

### 3. 🛠️ 增强和修复 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 主题只剩 深色 / 浅色 两档，「跟随 ComfyUI」已移除
- 新增 主题颜色配置页
    - 深色和浅色两套分别调整，互不影响
    - 颜色按 窗口 / 文字 / 线条 / 强调 / 全屏预览 五组排列，共 26 项
    - 支持导入 `ComfyUI` 官方导出的主题 JSON
    - 支持把自己的配色导出为 JSON (非 ComfyUI 官方主题格式)
    - 单项 / 整组 / 全部 都可以恢复默认
    - 右侧是全屏预览的真实组件样张，改一个颜色立刻能看到
- 配套节点（`XImageGet`、`XMediaListGet`、`XLoraGet` 等）的界面改为直接使用 `ComfyUI` 主题颜色不再跟随 `XDataHub`
    - 近期 ComfyUI (前端)版本有对主题颜色等相关做调整, 为确保稳定性 `XDataHub` 以后只会使用自己的颜色
    - 由于这些节点现在直接使用 `ComfyUI` 主题颜色, 可能导致某些元素的颜色不合适
- 修复 名称排序

### 4. 🛠️ 增强 `XListToPipe` 列表转管道束节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 名称 输入端口
    - 从 `XMediaListGet` 节点的名称输出端口接收数据

### 5. 🛠️ 增强 8个节点 视觉效果
- 用不到的参数会自动变灰，不用再猜「这项现在算不算数」
    - `XImageResize`：缩放基准、整除、补边等选择变化时，用不到的项跟着变灰
    - `XResolution`：尺寸模式、画面比例变化时，用不到的项跟着变灰
    - `XAudioProcess`：压缩 / 限幅等开关关闭时对应参数变灰，链式模式下四个步骤各管各的开关
    - `XAudioSave`：关闭「启用压缩」时，压缩相关参数变灰
    - `XMath`：开启「使用输入 A」并且真的接了线时，「基础 A」变灰
    - `XAnyGate10`：关闭「启用递归」时，「递归顺序」变灰
    - `XLatentLoad`：接了 `Latent` 输入口时，「Latent 文件」变灰
    - `XMarkdownSave`：头部 / 正文 / 尾部的输入口接线后，对应的手填文本变灰

### 6. 🛠️ 增强 `XResolution` 分辨率设置节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 尺寸模式 下拉
    - Resolution：直接给宽高
    - Megapixels：定画面比例 + 总像素数
    - Width only：只填宽度，高度按比例算
    - Height only：只填高度，宽度按比例算
- 新增 画面比例 下拉
    - 选「自定义」会多出两个框，手填 宽 : 高
    - 选「从图像」用所接图像的比例
    - 默认项改为 1:1

### 7. 🛠️ 增强 `XImageResize` 图像缩放节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 补边（Pad）
    - 可以补到指定的画面比例，也可以手填画布宽高
    - 选比例时画布会自动恰好容纳整张图，不会裁掉画面
    - 补边颜色可自定义
    - 关闭补边时不做任何校验，不影响原来的用法
- 新增 补边遮罩 输出
    - 新补出来的那一圈是 1，原图是 0
- 缩放基准新增三档
    - 不缩放（保持原始尺寸，只做整除、偏移和补边）
    - 按宽度
    - 按高度
- 补边的四项设置会一起写进「缩放设置」输出

### 8. 🛠️ 增强 `XImageCompare` 图像和遮罩 A/B 对比节点
`♾️ Xz3r0/Workflow-Processing`
- 优化节点界面样式
- 修复在 `Nodes 2.0` 界面 图片区域滚动 功能不正常的问题

### 9. 🛠️ 增强 `XLinker` 数据透传节点
`♾️ Xz3r0/Workflow-Processing`
- 优化节点界面样式

### 10. 🛠️ 增强和修复 `XAnyToString` 任意数据转文本节点
`♾️ Xz3r0/Workflow-Processing`
- 修复 `Nodes 2.0` 下结果文字无法选中复制

### 11. 🩹 修复或更改 其他节点
- 修复部分节点在 `Nodes 2.0` 界面的问题
- 调整 Tooltip (悬停提示)的样式
- 修复 ComfyUI 已弃用的API
- 修复部分节点的问题(我忘了还有什么)

---

### 1. 🛠️ Enhanced `XMediaListGet` Media Batch List Node
`♾️ Xz3r0/XDataHub`
- Removed pagination
    - Pagination conflicted with how grouping is used
- Added grouping
    - Files in the list can now be organised into groups
    - Click the Create Group button to put the selected ungrouped files into a new group
    - Or drag files straight onto a group header to drop them into that group
    - A group is ungrouped automatically when its last file is removed
- Group header
    - Arrow: collapse / expand the files in the group
    - Row number
    - Name: double-click to rename
    - Colour: 14 options (no red)
    - Settings button: rename, recolour, dissolve the group, or remove the group together with its files
    - Hold and drag the header to move the whole group at once
    - Click the header: ✔ ✖ ⇄ then apply to this group only; click again to cancel
- ✔ ✖ ⇄ can act on three scopes
    - Ungrouped / All / Grouped
    - The current scope is saved in the workflow
- Added drag reordering inside the list
    - Hold a file and drag up or down to change its order
    - Files can be dragged between groups; dragging one out returns it to ungrouped
- Added three outputs: Image Names / Video Names / Audio Names
    - They pass the enabled file names in the list to the Name ports of the `XListToPipe` node

### 2. 🛠️ Enhanced `XLoraGet` LoRA Loader Node
`♾️ Xz3r0/XDataHub`
- Added grouping
    - Group headers and the ✔ ✖ ⇄ scope work exactly as in `XMediaListGet`
- Added drag reordering inside the list
    - Hold a LoRA card and drag up or down to change the load order
- Added quick trigger word copying
    - Click the icon at the right end of a trigger word pill to copy that word
- Hover preview now supports video covers

### 3. 🛠️ Enhanced & Fixed `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- The theme is now Dark / Light only — Follow ComfyUI has been removed
- Added a theme colour editor
    - Dark and light are adjusted separately and never affect each other
    - Colours are grouped as Window / Text / Lines / Accent / Fullscreen Preview, 26 in total
    - Can import theme JSON exported from `ComfyUI` itself
    - Can export your own colours as JSON (not in ComfyUI's official theme format)
    - Single colour / whole group / everything can be reset to default
    - The right side is a live fullscreen preview of real components, so every change is visible instantly
- Companion nodes (`XImageGet`, `XMediaListGet`, `XLoraGet` and others) now use `ComfyUI` theme colours directly and no longer follow `XDataHub`
    - Recent ComfyUI (frontend) versions have been changing theme colours and related behaviour; to stay stable, `XDataHub` will only use its own colours from now on
    - Because these nodes now take colours straight from `ComfyUI`, some elements may end up with colours that do not suit them
- Fixed name sorting

### 4. 🛠️ Enhanced `XListToPipe` List-to-Pipe Node
`♾️ Xz3r0/Workflow-Processing`
- Added a Name input port
    - It receives data from the name outputs of `XMediaListGet`

### 5. 🛠️ Enhanced Visual Feedback in 8 Nodes
- Settings that would be ignored now grey themselves out, so you never have to guess whether a value still counts
    - `XImageResize`: scale basis, divisible and padding choices grey out whatever no longer applies
    - `XResolution`: size mode and aspect ratio grey out whatever no longer applies
    - `XAudioProcess`: compression and limiting parameters grey out when their toggles are Disabled; each of the four Chain steps has its own switch
    - `XAudioSave`: compression parameters grey out when Enable Compression is Disabled
    - `XMath`: Basic A greys out when Use Input A is Enabled and that input port is actually linked
    - `XAnyGate10`: Recursive Order greys out when Enable Recursive is Disabled
    - `XLatentLoad`: Latent File greys out once the latent input port is linked
    - `XMarkdownSave`: each manual text box greys out once its matching input port is linked

### 6. 🛠️ Enhanced `XResolution` Resolution Node
`♾️ Xz3r0/Workflow-Processing`
- Added a Size Mode dropdown
    - Resolution: give width and height directly
    - Megapixels: pick an aspect ratio plus a total pixel count
    - Width only: give only the width, height follows the ratio
    - Height only: give only the height, width follows the ratio
- Added an Aspect Ratio dropdown
    - Custom adds two fields so you can type your own width : height
    - From image takes the ratio from the connected image
    - The default is now 1:1

### 7. 🛠️ Enhanced `XImageResize` Image Resize Node
`♾️ Xz3r0/Workflow-Processing`
- Added padding
    - Pad to a chosen aspect ratio, or type the canvas width and height yourself
    - With a ratio the canvas always fits the whole picture, so nothing is cropped
    - Padding colour is configurable
    - Nothing is validated while padding is Disabled, so existing usage is unaffected
- Added a Pad Mask output
    - 1 on the newly added border, 0 on the original picture
- Three new scaling modes
    - None (keep the original size; only divisible, offset and padding apply)
    - Width
    - Height
- The four padding settings are carried in the Resize Settings output

### 8. 🛠️ Enhanced `XImageCompare` Image & Mask A/B Comparison Node
`♾️ Xz3r0/Workflow-Processing`
- Refined the node panel styling
- Fixed the image area not scrolling under `Nodes 2.0`

### 9. 🛠️ Enhanced `XLinker` Data Passthrough Node
`♾️ Xz3r0/Workflow-Processing`
- Refined the node panel styling

### 10. 🛠️ Enhanced & Fixed `XAnyToString` Any-to-String Node
`♾️ Xz3r0/Workflow-Processing`
- Fixed the result text not being selectable or copyable under `Nodes 2.0`

### 11. 🩹 Fixed or Changed Other Nodes
- Fixed some nodes misbehaving under `Nodes 2.0`
- Adjusted tooltip styling
- Fixed use of deprecated `ComfyUI` APIs
- Fixed issues in a few other nodes (forgot what else)

</details>

---

## 🎉 v2.9.2

<details>

### 1. 🩹 修复 `XControlPanel` 控制面板节点
`♾️ Xz3r0/Workflow-Processing`
- 修复「重启 ComfyUI」会另外新开一个命令行窗口来运行 ComfyUI 的问题

### 2. 🛠️ 增强和修复 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 修复更换 LoRA 封面后列表里还是旧图
- LoRA 卡片和详情预览改用图片缓存缩略图
  - 卡片用 300 像素、详情顶部预览用 720 像素，基于 `XDataHub` 的图片缓存缩略图设置，全屏预览仍然是原图
  - 换封面时自动清理旧缩略图文件
- 新增 加载中的提示
  - 全屏预览、LoRA 详情预览在加载大图或大视频时显示「转圈 + 加载中」

### 3. 🛠️ 增强和修复 `XMaskEditor` 遮罩编辑器
`♾️ Xz3r0/XDataHub - XImageGet & XMediaListGet`
- 修复超大图片保存遮罩或颜色后整体往左上偏移
- 优化减少调整画笔大小时的卡顿
- 新增 加载中的提示
  - 加载大图显示「转圈 + 加载中」

---

### 1. 🩹 Fixed `XControlPanel` Control Panel Node
`♾️ Xz3r0/Workflow-Processing`
- Fixed Restart ComfyUI opening a second command-line window to run ComfyUI

### 2. 🛠️ Enhanced & Fixed `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- Fixed the list still showing the old image after replacing a LoRA cover
- LoRA cards and the detail preview now use the cached image thumbnails
  - Cards use 300 px and the detail header preview uses 720 px, following the `XDataHub` image thumbnail cache setting; the fullscreen preview still uses the original image
  - Old thumbnail files are cleaned up automatically when a cover is replaced
- Added loading hints
  - The fullscreen preview and the LoRA detail preview show a spinner with "Loading…" while a large image or video loads

### 3. 🛠️ Enhanced & Fixed `XMaskEditor` Mask Editor
`♾️ Xz3r0/XDataHub - XImageGet & XMediaListGet`
- Fixed the saved mask or paint layer shifting toward the top-left on very large images
- Reduced stuttering when resizing the brush
- Added a loading hint
  - Loading a large image shows a spinner with "Loading…"

</details>

---

## 🎉 v2.9.1

<details>

### 1. 🛠️ 增强 `XControlPanel` 控制面板节点
`♾️ Xz3r0/Workflow-Processing`
- 调整 更换 ComfyUI 版本 功能的执行方式
  - 原先是在 ComfyUI 运行时直接装依赖，但依赖包 `comfy-aimdo` 的 `aimdo.dll` 一直被正在运行的 Python 进程占用，文件覆盖不了，安装就会失败
  - 现在改为：从 GitHub 拉取代码 → 当前 ComfyUI 的 Python 进程退出（只退它自己，不会动其它进程）→ 新的命令行窗口安装依赖 → 依赖装好后自动启动 ComfyUI

---

### 1. 🛠️ Enhanced `XControlPanel` Control Panel Node
`♾️ Xz3r0/Workflow-Processing`
- Changed how the Switch ComfyUI Version feature works
  - It used to install dependencies while ComfyUI was running, but `comfy-aimdo`'s `aimdo.dll` was held open by the running Python process, so the file could not be replaced and the install failed
  - The new flow is: pull the code from GitHub → the current ComfyUI Python process exits (only itself, never other processes) → a new command-line window installs the dependencies → ComfyUI starts automatically once the install finishes

</details>

---

## 🎉 v2.9.0

<details>

### 1. ⭐ 新增 `XMediaListGet` 媒体批量列表节点
`♾️ Xz3r0/XDataHub`
- 从 `XDataHub` 将媒体文件（图片、视频、音频）单选 / 多选拖拽或发送到此节点对应的文件类型的列表中
- 输出
  - 图片 列表格式数据
  - 图片遮罩 列表格式数据
  - 图片数量 (`XListPull`)
  - 视频 列表格式数据
  - 视频数量 (`XListPull`)
  - 音频 列表格式数据
  - 音频数量 (`XListPull`)
    - 对应类型的媒体文件无数据时，输出`None`空值
- 文件支持单独启用 / 禁用，但最多启用`50`个媒体文件（每个类型）, 和 `XPipe`、`XList` 系列节点的上限一致
- 图片支持遮罩编辑器
  - 遮罩会根据图片的顺序一同输出，没有编辑的遮罩以纯黑遮罩图（无遮罩数据）输出
- 自动启用或禁用对应数据加载输出
  - 假设节点同时添加并启用了图片、视频和音频, 即使只有图片的列表端口连接到其他节点使用, ComfyUI 默认情况下依然会加载视频和音频文件导致占用系统资源, 仅节点所有的输出端口都没有连接才会默认为不加载
  - 这个功能会根据输出端口是否有连接其他节点来自动判断启用或禁用对应类型输出（禁用时效果为媒体文件类型按钮灰显）
- 媒体文件全屏预览（点击列表文件名左侧的缩略图进入）
    - `←` / `→` 切换文件，滚轮以鼠标位置为中心缩放，按住拖动平移，双击复位，`Esc` 关闭
    - 底部列出当前分类的全部文件，标出启用顺序
    - 屏幕右上角新增对当前预览文件的启用 / 禁用开关和遮罩编辑器按钮（图片）
    - 视频和音频用与 `XVideoGet`、`XAudioGet` 同一套播放器（含 300% 音量放大），静音 / 自动播放 / 循环的默认状态跟随 `XDataHub` 的设置
- 拖放媒体文件到列表时支持插入或替换
  - 拖拽到节点的文件类型和当前分类不正确时会提示，鼠标移到正确对应的媒体文件分类按钮上就能自动切换
- 其余面板功能：
  - 撤销 / 重做
  - 类型警告开关（连线类型不正确时用红光效果提醒）
  - 刷新（重新检查文件还在不在，文件丢失时会泛红色效果）
  - 全部启用 / 全部禁用 / 反转开关
  - 每页文件可显示数量的调整滑块（每页显示`5 - 50`个文件）
  - 翻页
  - 清空当前分类列表

### 2. 🛠️ 增强 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 支持多选文件（图片、视频、音频和 LoRA）
  - `Ctrl/Cmd + 点击` 加减单个文件（按用户点选顺序排列，不受当前名称或时间排序影响）
  - `Shift + 点击` 选中一段连续的文件
  - `Ctrl/Cmd + A` 选中当前页的全部文件
    - 只有鼠标悬停在 `XDataHub` 窗口里（窗口可见、未收起）时才可触发
    - 文本类只有「选择当前文件」，LoRA 封面修改的预览里不会出现这两个按钮
- 全屏预览右上角新增「选择当前文件」和「加入多选 / 移出多选」按钮，选中的文件在底部列表里会同步标出
  - 文本文件的全屏预览没有「加入多选 / 移出多选」按钮
- 支持多选媒体文件（图片、视频、音频）拖拽到 ComfyUI 画布空白处快捷创建 `XMediaListGet` 节点
- 支持单选 / 多选 LoRA 文件拖拽到 ComfyUI 画布空白处快捷创建 `XLoraGet` 节点
- 支持拖拽文本到 ComfyUI 画布空白处快捷创建 `XStringGet`
- 当发送多个媒体文件到节点 `XMediaListGet` 且里面已经有文件时，「发送」会变成「追加」和「替换」两个按钮
    - 按钮上显示共追加几个（基于 `XMediaListGet` 节点已启用的文件数量会显示其中有多少个以禁用状态加入），替换前会出现文件被清理的提示信息
- 支持多选 LoRA 拖拽或发送到 `XLoraGet`
- 发送时节点列表只列出合适的节点类型，例如 LoRA 和文本不会出现 `XMediaListGet`

### 3. 🛠️ 增强 `XLoraGet` LoRA 加载节点
`♾️ Xz3r0/XDataHub`
- 支持从 `XDataHub` 拖入多个 LoRA 到列表

### 4. 🛠️ 增强 `XMaskEditor` 遮罩编辑器
`♾️ Xz3r0/XDataHub - XImageGet & XMediaListGet`
- 优化性能，超大分辨率图片更加流畅

---

### 1. ⭐ Added `XMediaListGet` Media Batch List Node
`♾️ Xz3r0/XDataHub`
- Drag or send media files (images, videos, audio) from `XDataHub` — one at a time or in a multi-selection — into the list that matches their file type on this node
- Outputs
  - Images, as a list
  - Image masks, as a list
  - Image count (`XListPull`)
  - Videos, as a list
  - Video count (`XListPull`)
  - Audio, as a list
  - Audio count (`XListPull`)
    - A type with no media files outputs an empty `None` value
- Each file has its own switch, with at most `50` enabled media files per type — the same cap as the `XPipe` and `XList` nodes
- Images support the mask editor
  - Masks are output together with the images, in the same order; images without an edited mask output a plain black mask (no mask data)
- Loading for each type is enabled or disabled automatically
  - Say a node holds enabled images, videos and audio at the same time: even when only the image list port is connected to another node, ComfyUI would by default still load the videos and audio and waste system resources; loading is only skipped when none of the node's output ports are connected
  - The node looks at whether each output port is connected and enables or disables that type's loading accordingly (a disabled type shows its media-type button greyed out)
- Fullscreen media preview (click the thumbnail to the left of a file name)
    - `←` / `→` to switch files, wheel to zoom around the cursor, drag to pan, double-click to reset, `Esc` to close
    - The bottom strip lists every file in the current category and marks its enable order
    - The top-right corner gained a switch for the file being previewed and a mask editor button (images)
    - Videos and audio use the same player as `XVideoGet` and `XAudioGet` (including the 300% volume boost); their mute / autoplay / loop defaults follow the `XDataHub` settings
- Dropping media files onto the list inserts or replaces
  - Dropping a file whose type does not match the current category explains where it belongs; hovering the matching media-type button switches to it
- The rest of the panel:
  - Undo / redo
  - A type warning switch (glows red when the link's type does not match)
  - Refresh (re-checks whether the files are still there; missing files glow red)
  - Enable all / disable all / invert switches
  - A slider for how many files to show per page (`5 - 50` files per page)
  - Paging
  - Clear the current category list

### 2. 🛠️ Enhanced `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- Multi-select files (images, videos, audio and LoRA)
  - `Ctrl/Cmd + click` adds or removes a single file (kept in the order you clicked, regardless of the current name or date sort)
  - `Shift + click` selects a continuous run of files
  - `Ctrl/Cmd + A` selects every file on the current page
    - It only triggers while the pointer is over the `XDataHub` window (visible and not collapsed)
    - Text items only offer "Select this file"; the LoRA cover editor preview shows neither of these two buttons
- The fullscreen preview's top-right corner gained "Select this file" and "Add to selection / Remove from selection"; selected files are marked in the bottom strip as well
  - Text fullscreen previews have no "Add to selection / Remove from selection" button
- Multi-select media files (images, videos, audio) and drop them on an empty canvas area to create an `XMediaListGet` node
- Drag one or several LoRA files onto an empty canvas area to create an `XLoraGet` node
- Drag text onto an empty canvas area to create an `XStringGet`
- When sending several media files to an `XMediaListGet` that already holds files, "Send" becomes "Add" and "Replace"
    - The button shows how many files will be added in total (based on how many files the `XMediaListGet` already has enabled, it also shows how many of them are added as Disabled), and Replace warns about the files that will be cleared first
- Drag or send several LoRAs to `XLoraGet`
- The target node list only shows suitable node types, e.g. LoRA and text never appear for `XMediaListGet`

### 3. 🛠️ Enhanced `XLoraGet` LoRA Loader Node
`♾️ Xz3r0/XDataHub`
- Several LoRAs can be dragged from `XDataHub` into the list

### 4. 🛠️ Enhanced `XMaskEditor` Mask Editor
`♾️ Xz3r0/XDataHub - XImageGet & XMediaListGet`
- Optimized performance, ultra-large resolution images are smoother

</details>

---

## 🎉 v2.8.0

<details>

### 1. 🛠️ 增强和修复 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 新增 Lora 封面编辑功能
    - 编辑 Lora 时可直接从电脑选择一张图片作为封面（png / jpg / jpeg / webp / bmp / gif），不用再去文件夹里手动改名摆放
    - 封面文件就放在模型旁边，换电脑或拷贝模型文件夹时会一起跟走
- 新增 Lora 视频封面功能
    - 支持 mp4 / webm / mov 三种格式，单个文件不超过 100MB
    - 卡片上只显示第一帧，点预览才播放（可拖动进度条），与媒体库里的视频表现一致
    - 同一目录下的同名视频也会被自动当成封面（以前只认图片）
- 新增 覆盖与删除封面的确认提示
    - 覆盖或删除封面时会先弹确认框并列出将被改动的文件名，已有封面不会被静默替换
    - 只读目录、格式不支持、文件过大都会给出明确提示，不会静默失败
- 修复在子图里拖放媒体文件无法自动创建加载节点的问题

### 2. 🩹 修复 `XImageCompare` 图像和遮罩 A/B 对比节点
`♾️ Xz3r0/Workflow-Processing`
- 修复子图里的节点收不到执行中的实时预览、执行结束后浮层不清理（残留上一张图）的问题
- 修复子图里出现第二个原生预览图的问题

### 3. 🛠️ 增强 `XControlPanel` 控制面板节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 重启过程的画布弹窗提示
    - 确认重启后立即在画布中央弹出，显示「正在重启 ComfyUI…」与转圈图标，并显示已等待的秒数
    - 重启完成或等待超时后，弹窗切换为对应状态并给出「刷新网页」按钮，点一下即刷新（等同手动刷新）
- 更改版本获取后的提示显示方式

---

### 1. 🛠️ Enhanced & Fixed `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- Added Lora cover editing
    - Edit a Lora and pick an image (png / jpg / jpeg / webp / bmp / gif) straight from your computer as its cover, instead of renaming and placing a file by hand
    - The cover file lives beside the model, so it travels with the model folder when you move or copy it
- Added Lora video covers
    - Supports mp4 / webm / mov, up to 100 MB per file
    - The card shows only the first frame; playback starts from the preview (with a seekable progress bar), matching videos elsewhere in the node
    - A same-name video in the Lora folder is now picked up automatically (previously only images were)
- Added confirmation before overwriting or removing a cover
    - Overwriting or removing asks first and lists exactly which files will be changed, so an existing cover is never replaced silently
    - Read-only folders, unsupported formats and oversized files all report a clear message instead of failing silently
- Fixed media files dropped inside a subgraph not creating a loader node

### 2. 🩹 Fixed `XImageCompare` Image & Mask A/B Comparison Node
`♾️ Xz3r0/Workflow-Processing`
- Fixed nodes inside a subgraph not receiving the live preview during execution, and the overlay not being cleaned up afterwards (leaving the previous frame visible)
- Fixed a second native preview area appearing inside subgraphs

### 3. 🛠️ Enhanced `XControlPanel` Control Panel Node
`♾️ Xz3r0/Workflow-Processing`
- Added a restart progress dialog
    - It appears in the middle of the canvas as soon as a restart is confirmed, showing "Restarting ComfyUI…", a spinner and the elapsed seconds
    - On completion or timeout the dialog switches to the matching state and offers a "Refresh page" button that reloads the page (same as a manual refresh)
- Changed how version fetches are reported

</details>

---

## 🎉 v2.7.1

<details>

### 1. 🩹 修复 `XListCreate` 数据列表生成节点
`♾️ Xz3r0/Workflow-Processing`
- 修复新版 ComfyUI 前端下，刷新网页或重新打开工作流后输入端口顺序错乱的问题
    - 现象举例：原本连接了 1–20 号输入端口，刷新后变成 1、10…19、2、3…，中间的 21 还会不见
    - 原因：前端的「自动加端口」在找插入位置时用名字前缀匹配，`input1` 会同时命中 `input10`…`input19`
    - 现在加载完成后、以及每次连接变化后，都会按端口号把顺序排回来，并把末尾多余的空白端口收成一个
- 修复端口类型没有正确还原的问题
    - 端口重排后会重新按当前连线计算一次类型，输入端口和「列表」输出不再停在 `*`
    - 下游 `XListPull` 的「数据 N」输出端口改为读取上游端口的实时类型，不再被建立连线时记下的旧值卡住

### 2. 🩹 修复 `XPipe` / `XPipeGate` 合并成子图后的端口错位
`♾️ Xz3r0/Workflow-Processing`
- 修复把节点合并进子图后，外壳与子图内部的连线挂错端口、丢线的问题
    - 现象举例：合并后某个数据口跑到很靠后的端口（如 49/50），另一个端口没有连接
    - 原因：合并的一瞬间前端还在重建连线，此时去重排端口，会把某根线临时停在一个空闲端口上而没能挪回去
    - 现在：连线记录还没稳定时不做重排；万一重排失败会回滚，不再把线留在临时位置
- 修复子图内部的连线映射
    - 按「子图输入的名字 = 端口名」把连线搬回它该在的端口
- 修复合并后端口名字和类型丢失
    - 子图内部的 `XPipe` 端口重新显示 `[1] MODEL` 这类名字，类型也不会丢
    - 数据束（名字/类型）现在能穿过子图外壳继续传给下游节点（如 `XPipeGate`）
- 修复子图外壳的数据口上冒出的「开关」
    - 那是内部的 `type_warning` 控件被前端错误地提升到了数据口上，现在已经从源头和现场两头堵住

### 3. 🩹 修复 `XImageCompare` 图像和遮罩 A/B 对比节点
`♾️ Xz3r0/Workflow-Processing`
- 修复新版 ComfyUI 前端下节点出现两个图片预览区域的问题
    - 新版前端把原生预览改成由界面组件直接读取节点输出来画，现在按官方开关告诉它「本节点自己画预览」，并同步清掉前端缓存里的输出图片
- 导致此问题的改动来自 ComfyUI 前端版本 1.53.2，从 ComfyUI 0.37.0 版本开始受影响

### 4. 🩹 修复多个节点内部控件残留的输入圆点
`♾️ Xz3r0/Workflow-Processing` / `♾️ Xz3r0/XDataHub`
- 修复内部状态控件被隐藏后，节点界面上仍残留一个可点的连接圆点的问题
    - 原因：Python 侧只写 `socketless` 并不能去掉前端的输入槽，必须在前端显式移除
    - 而且每次打开工作流都会重建输入槽，所以每次都要重新移除一次
- 已修复的节点：
    - `XLoraGet`（lora_stack）
    - `XSeed`（种子值相关的 4 个内部控件）
    - `XPipeGate`（port_names，以及超出可见范围的 enable_N 开关口）
    - `XPipe`（port_names、type_warning）
    - `XImageCompare`（对比状态相关的内部控件）
    - `XImageGet`（media_ref、x_mask_ref、x_paint_ref、x_transform_state）
    - `XStringGet` / `XAudioGet` / `XVideoGet`（text_value / title_value / media_ref）

---

### 1. 🩹 Fixed `XListCreate` Data List Creator Node
`♾️ Xz3r0/Workflow-Processing`
- Fixed input ports coming back in the wrong order after a browser refresh or reopening a workflow on newer ComfyUI frontends
    - Example: ports 1–20 were connected, but after a refresh they showed as 1, 10…19, 2, 3…, with port 21 missing
    - Cause: the frontend's auto-grow finds insert positions by name prefix, so `input1` also matches `input10`…`input19`
    - The order is now sorted back by port number after loading and after every connection change, and surplus empty tail ports are trimmed to one
- Fixed port types not being restored
    - After reordering, types are recalculated from the current links, so the inputs and the List output no longer stay stuck at `*`
    - `XListPull`'s Data N outputs now read the upstream port's live type instead of the stale value captured when the link was first drawn

### 2. 🩹 Fixed Port Misalignment in `XPipe` / `XPipeGate` After Merging Into a Subgraph
`♾️ Xz3r0/Workflow-Processing`
- Fixed links landing on the wrong ports or getting lost between the subgraph shell and its interior
    - Example: after merging, one data port ends up far down the list (e.g. 49/50) and another has no connection
    - Cause: the frontend is still rebuilding links at the moment of merging; reordering ports then can leave a link parked on a free port instead of moving it back
    - Now: no reordering while the link registry is unsettled, and a failed reorder rolls back instead of leaving links parked
- Fixed the interior link mapping
    - Links are moved back to their correct port by matching "subgraph input name = port name"
- Fixed port names and types being lost after merging
    - `XPipe` ports inside the subgraph show their names (e.g. `[1] MODEL`) again, and types survive
    - Bundle names/types now pass through the subgraph shell to downstream nodes (such as `XPipeGate`)
- Fixed a stray "switch" appearing on a subgraph shell data port
    - It was the internal `type_warning` control wrongly promoted onto a data port; this is now blocked at the source and cleaned up in place

### 3. 🩹 Fixed `XImageCompare` Image & Mask A/B Comparison Node
`♾️ Xz3r0/Workflow-Processing`
- Fixed two image preview areas showing at once on newer ComfyUI frontends
    - The newer frontend renders the native preview directly from the node output; the node now uses the official flag to say "I draw my own preview" and also clears the frontend's cached output images
- The change causing this issue was introduced in ComfyUI frontend version 1.53.2, affecting ComfyUI 0.37.0 and later

### 4. 🩹 Fixed Lingering Input Dots From Internal Controls on Several Nodes
`♾️ Xz3r0/Workflow-Processing` / `♾️ Xz3r0/XDataHub`
- Fixed a clickable connection dot remaining on the node after an internal state control is hidden
    - Cause: `socketless` on the Python side does not remove the frontend input slot; it must be removed explicitly in JS
    - The input slot is rebuilt every time a workflow is opened, so the removal has to run on every load
- Fixed nodes:
    - `XLoraGet` (lora_stack)
    - `XSeed` (the four seed-related internal controls)
    - `XPipeGate` (port_names, plus out-of-range enable_N toggle slots)
    - `XPipe` (port_names, type_warning)
    - `XImageCompare` (comparison-state internal controls)
    - `XImageGet` (media_ref, x_mask_ref, x_paint_ref, x_transform_state)
    - `XStringGet` / `XAudioGet` / `XVideoGet` (text_value / title_value / media_ref)

</details>

---

## 🎉 v2.7.0

<details>

### 1. 🛠️ 增强和修复 `XAnyToString` 任意数据转文本节点
`♾️ Xz3r0/Workflow-Processing`
- 修复 上游接的是列表输出时，节点面板只显示第一条内容的问题
    - 现在会按 `[序号]` 把每一条都显示出来，一眼就能看出共有几项
- 新增 完整显示 开关
    - 开启后节点面板里显示完整内容：张量、数组这类数据会把每个元素都打印出来，不再用 `...` 省略中间部分
    - 只管你在节点界面里看到的文字
    - 默认为：关闭
- 新增 完整输出（字符串）开关
    - 开启后 STRING 输出端口和 xdata 内容都是完整的，下游节点拿到的就是完整文本
    - 只管传给下游节点的内容，不影响节点面板的显示
    - 默认为：关闭
- 内容很长时节点顶部会出现进度条，避免长时间转换看起来像卡死

### 2. 🛠️ 增强和修复 `XAudioProcess` 音频处理节点
`♾️ Xz3r0/Workflow-Processing`
- 支持一次处理一批多条音频（例如列表数据）：每条分别处理，处理完再一起输出
    - 输出前会检查这一批音频的长度是否一致，对不齐时会明确提示，让你改成逐条处理
- 处理时节点会显示进度条
- 没有声音的音频自动跳过效果处理，原样返回（重采样除外，改采样率和有没有声音无关）
    - 「没有声音」按峰值判断，真正的静音和音量低到几乎没有声音都算
    - 这么做是因为无声音频让 FFmpeg 量不出响度，硬要处理会直接报错
- NaN / Inf 这类坏数值会自动清成 0，并在日志里给出提示
    - 这种数据通常来自上游音频解码出问题，不清掉会让 FFmpeg 报错
- 修复 半精度音频（fp16 / bf16）重采样报错的问题

### 3. 🛠️ 增强 `XAudioSave` 音频保存节点
`♾️ Xz3r0/File-Processing`
- 支持一次保存一批多条音频（例如列表数据）
    - 每条音频单独存成一个文件，文件名自动加序号，不会互相覆盖
    - 「保存路径」输出改为用分号 `;` 连接全部文件路径
- 没有声音的音频自动跳过响度处理，直接按目标格式存文件（不会再报错）
- 存文件前会清掉 NaN / Inf 坏数值，避免文件里出现满幅爆音
- 音频响度量不出来时会保留第一遍的处理结果，而不是让整个保存失败

### 4. 🛠️ 增强 `XController` 通用控制组件节点
`♾️ Xz3r0/Workflow-Processing`
- 设置区的折叠 / 展开状态现在会被记住，随工作流一起保存
    - 重新打开工作流时保持上次的样子
    - 默认展开

### 5. 🩹 修复 `XListCreate` 与 `XListRestore` 数据列表节点
`♾️ Xz3r0/Workflow-Processing`
- 一个输入都没接通时，「列表」输出改为一个空值 `None`（数量仍为 0），不再输出空列表
    - 空列表会让下游节点取数据时报错，空值则让下游照常运行（和端口没连接时的空值表现一致）
- `XListRestore` 收到的数据全是 `None` 时按「空」处理，行为与 `XListCreate` 对齐

### 6. 🛠️ 增强 `XMaskEditor` 遮罩编辑器
`♾️ Xz3r0/XDataHub - XImageGet`
- 新增 颜色区域反转 按钮
    - 颜色层：画过的地方和没画的地方互换
- 新增 遮罩区域反转 按钮
    - 遮罩层：画过的地方和没画的地方互换
- 反转会保留画笔的柔边过渡，反转后的边缘依旧平滑

### 7. 🩹 修复 `XPipe` / `XPipeGate` / `XListPull` 节点的插槽连线
`♾️ Xz3r0/Workflow-Processing`
- 修复新版 ComfyUI 前端下，节点端口重新排序或增删后连线错位、丢失的问题
    - 涉及 `XPipe`、`XPipeGate` 的端口排序，以及 `XListPull` 的输出端口排序
- 原因说明：新版前端把「哪个端口连着哪条线」单独存了一份，原来直接改端口数组的做法会让这份记录和界面上看到的端口对不上
- 导致此问题的改动来自 ComfyUI 前端版本 1.53.0 引入, 从 ComfyUI 0.36.0 版本 (前端版本 1.53.6) 开始

---

### 1. 🛠️ Enhanced & Fixed `XAnyToString` Any-to-String Node
`♾️ Xz3r0/Workflow-Processing`
- Fixed: when the upstream input is a list output, the node panel showed only the first item
    - Every item is now shown with a `[number]` prefix, so you can see how many there are at a glance
- Added Full Display toggle
    - When Enabled, the node panel shows long content in full: tensors and arrays print every element instead of skipping the middle with `...`
    - Only changes what you see in the node panel
    - Default: Disabled
- Added Full Output (String) toggle
    - When Enabled, the String output and the xdata payload carry the complete content for downstream nodes
    - Only changes what downstream nodes receive; it does not change the panel
    - Default: Disabled
- A progress bar appears at the top of the node for long conversions, so a slow conversion does not look like a freeze

### 2. 🛠️ Enhanced & Fixed `XAudioProcess` Audio Processing Node
`♾️ Xz3r0/Workflow-Processing`
- Several audios can now be processed at once (for example a list): each one is processed on its own and they all come out together
    - Before outputting, the batch is checked for equal length; if they do not match you get a clear message telling you to process them one at a time
- The node shows a progress bar while it works
- Silent audio skips the effects and passes through unchanged (apart from Resample, which works the same whether there is sound or not)
    - "Silent" is judged by peak level: true silence, and audio so quiet it is essentially silent, both count
    - This is because FFmpeg cannot measure loudness on silent audio, and forcing it through ends in an error
- NaN / Inf values are cleaned to 0, with a note in the log
    - This usually comes from an upstream audio decode problem; leaving them in makes FFmpeg fail
- Fixed: resampling half-precision audio (fp16 / bf16) no longer errors

### 3. 🛠️ Enhanced `XAudioSave` Audio Save Node
`♾️ Xz3r0/File-Processing`
- Several audios can now be saved at once (for example a list)
    - Each audio is saved as its own file, with an automatic number in the name so they do not overwrite each other
    - The Saved Path output joins every path with a semicolon `;`
- Silent audio skips loudness processing and is saved straight to the target format (no more errors)
- NaN / Inf values are cleaned out before writing, so files no longer get full-scale blasts
- When loudness cannot be measured, the first pass is kept instead of failing the whole save

### 4. 🛠️ Enhanced `XController` Universal Control Components Node
`♾️ Xz3r0/Workflow-Processing`
- The collapsed / expanded state of the settings area is now remembered and saved with the workflow
    - Reopening the workflow restores the last state
    - Default: Expanded

### 5. 🩹 Fixed `XListCreate` & `XListRestore` Data List Nodes
`♾️ Xz3r0/Workflow-Processing`
- With nothing connected, the List output is now a single empty value `None` (Count stays 0) instead of an empty list
    - An empty list makes downstream nodes fail when they pick items; an empty value lets them run normally (same as a port with nothing connected)
- `XListRestore` treats a payload of all `None` as empty, matching `XListCreate`

### 6. 🛠️ Enhanced `XMaskEditor` Mask Editor
`♾️ Xz3r0/XDataHub - XImageGet`
- Added an Invert Color Area button
    - Color layer: swap painted and unpainted areas
- Added an Invert Mask Area button
    - Mask layer: swap painted and unpainted areas
- Inverting keeps the soft brush edges, so the boundary stays smooth

### 7. 🩹 Fixed Slot Links of `XPipe` / `XPipeGate` / `XListPull` Nodes
`♾️ Xz3r0/Workflow-Processing`
- Fixed links going out of place or being lost when ports are reordered or added/removed on newer ComfyUI frontends
    - Affects port ordering on `XPipe` and `XPipeGate`, and output port ordering on `XListPull`
- Why it happened: newer frontends keep a separate record of "which port carries which link", and the old approach of editing the port array directly left that record out of sync with the ports you see
- The change causing this issue was introduced in ComfyUI frontend version 1.53.0, and it took effect starting from ComfyUI version 0.36.0 (frontend version 1.53.6).

</details>

---

## 🎉 v2.6.0

<details>

### 1. ⭐ 新增 `XPrimitiveCombo` 下拉选择桥接节点
`♾️ Xz3r0/Workflow-Processing`
- 节点自带一个下拉选择框，把选中的选项直接作为文本输出
- 用法：把本节点的 COMBO 输出端口连接到目标节点的下拉选择框控件上，选中的选项会同步到目标控件，同时通过 STRING 输出端口把选项值作为文字传给下游节点
- 适合在想把选项通过字符串进行保存或传递给其他节点的情况下使用

### 2. ⭐ 新增 `XController` 通用控制组件节点
`♾️ Xz3r0/Workflow-Processing`
- 一个节点提供多种手动控制组件，通过下拉菜单切换组件类型：
    - 旋钮
    - 横向滑块
    - 竖向推子
    - 开关
    - 按压按钮
    - XY 坐标面板

### 3. ⭐ 新增 `XAudioProcess` 音频处理节点
`♾️ Xz3r0/Workflow-Processing`
- 提取自`XAudioSave`节点的音频处理功能
- 对于在工作流中只需要音频处理而不需要保存为音频文件时使用
- 支持选择的处理功能：
    - 重采样（转换采样率）
    - 压缩
    - 标准化
    - 限制峰值
    - 完整链（`XAudioSave`节点的完整音频处理流程）

### 4. ⭐ 新增 `XImagePreview` 图像/遮罩预览节点
`♾️ Xz3r0/Workflow-Processing`
- 查看图像或遮罩的预览效果
- 没有图像或遮罩数据输入时（`None`）也可以正常执行（但是不刷新显示图像），不会像 ComfyUI 原生的图像预览节点执行报错
- 有输入时预览并原样传给下游节点
- 我原本就设计了让`XImageCompare`节点充当图像/遮罩预览节点，但是由于`XImageCompare`有自定义前端界面导致节点界面尺寸不能拉到很小，对于某些工作流场景下还是需要这样一个节点界面可以更小的节点更合适

### 5. ⭐ 新增 `XKleinRefListConditioning` 多参考图 Klein 条件节点
`♾️ Xz3r0/Workflow-Processing`
- 把多张参考图（列表形式）转换为 FLUX.2-klein 的参考条件，并加入正面和负面条件链
- 参考图按顺序处理，最多应用 50 张参考帧

### 6. ⭐ 新增 `XListCreate` 数据列表生成节点
`♾️ Xz3r0/Workflow-Processing`
- 把多个已连接的输入打包成一条紧凑列表（只包含接通的内容，空端口自动跳过）
- 输出：
    - 列表（按端口顺序排列的已连接内容）
    - 数量（数据个数）
    - 位置记录（每个数据原本来自哪个端口，供 XListRestore 还原）
- 搭配 XListPull 可以把列表拆回独立的端口数据来单独使用

### 7. ⭐ 新增 `XListPull` 数据列表拉取节点
`♾️ Xz3r0/Workflow-Processing`
- 把一条列表拆成一个个独立的输出端口（数据 1、数据 2……），每个数据都有自己的端口
- 接上列表（来自 XListCreate 或其他任意列表）后，用数量值决定显示多少个端口

### 8. ⭐ 新增 `XListRestore` 数据列表还原节点
`♾️ Xz3r0/Workflow-Processing`
- 把批量处理后的列表数据放回原来的位置
- 配合 XListCreate 使用：先打包成紧凑列表 → 批量处理 → 再按位置记录把每个数据还原回原来的端口位置
- 没有被占用的位置自动变成空（None），下游按位置读取的节点始终对齐，不会错位
- 使用示例: 
    A: XListCreate 图像数据列表 → B: XImageResize 缩放后的图像数据 → 列表输入 C: XListRestore，再将 A: XListCreate 的槽位映射端口连接 C: XListRestore 的槽位映射端口

### 9. ⭐ 新增 `XListToPipe` 列表转管道束节点
`♾️ Xz3r0/Workflow-Processing`
- 把列表装进 XPipe 数据束（数据束 = 一次打包传一整组数据+名字的容器），让它能接入 XPipe 家族节点继续传递
- 列表元素依次填入第 1..N 个端口位置（最多 50 个），没填的位置保持为空
- 数量输入决定数据束有多少个端口位置
- 列表数据和数量数据从`XListCreate`或`XListRestore`节点接入即可轻松转为 XPipe 数据束来使用

### 10. ⭐ 新增 `XPipeGate` 管道束门控节点
`♾️ Xz3r0/Workflow-Processing`
- 最多 50 路通道的开关面板，每路可以独立启用或关闭
- 每路的值可以来自接入的 XPipe 数据束，也可以来自它自己的直连输入；关闭的通道不输出
- 即使没有接入数据束，输出端也始终输出一个合法的数据束

### 11. ⭐ 新增 `XPipeRecursive` 管道束递归节点
`♾️ Xz3r0/Workflow-Processing`
- 按你自定义的取数顺序扫描 XPipe 数据束，返回第一个找到的值
- 顺序用 `-` 分隔的端口序号写（例如 `1-3-5` 或 `50-1-2`），先扫到有值就返回它

### 12. 🛠️ 增强和修复 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 新增 拖放媒体文件到画布自动创建节点功能
    - 把图片、视频、音频文件（Lora 除外）从 XDataHub 拖到 ComfyUI 画布空白处，自动创建对应的加载节点（XImageGet / XVideoGet / XAudioGet）
    - 设置面板中提供开关控制，默认为：开启
- 移除 ComfyUI 启动时自动扫描 Lora 文件的功能 | 已在v2.5.2提前更新
- 修复 执行工作流时界面卡住的问题 | 已在v2.5.2提前更新
- 修复 设置面板重绘异常的问题

### 13. 🛠️ 增强 `XAnyToString` 任意数据转文本节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 预览输出的字符串功能（节点界面上直接显示转换后的文本内容）

### 14. 🩹 修复 `XAudioGet` 与 XDataHub 配套的 音频数据接收节点
`♾️ Xz3r0/XDataHub`
- 修复部分音频文件解码报错的问题

### 15. 🛠️ 增强 `XAudioSave` 音频保存节点
`♾️ Xz3r0/File-Processing`
- 更改音频文件和工作流元数据的保存方式，更稳定可靠
    - WAV 保存不再依赖系统中安装的 FFmpeg 程序
    - FLAC 保存的工作流信息（元数据）不再受系统命令长度限制，能完整写入
- FLAC 保存仅支持常见声道布局（单声道、立体声、4 声道、5.1、7.1），不支持的声道组合会给出提示

### 16. 🛠️ 增强 `XControlPanel` 控制面板节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 更换 ComfyUI 版本功能
    - 显示当前使用的 ComfyUI 版本
    - 一键切换到任意官方版本（从 ComfyUI 官方 Github 仓库拉取正式版或开发版数据）
    - 切换完成后重启 ComfyUI 会自动尝试安装依赖包
- 更改节点自定义组件的边框样式

### 17. 🛠️ 增强 `XImageCompare` 图像和遮罩 A/B 对比节点
`♾️ Xz3r0/Workflow-Processing`
- 为显示图像区域尺寸设置上限，放大视图时预览区域不再卡顿

### 18. 🛠️ 增强 `XImageResize` 图像缩放节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 无输入时跳过 开关
    - 开启后，没有连接输入图像时直接输出空值（None）而不是报错，方便使用 Gate 门控节点搭建可选分支
    - 默认为：关闭
    - 该开关可以随缩放设置链传递到下游 XImageResize 节点

### 19. 🛠️ 增强 `XLinker` 数据透传节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 类型不兼容警告 开关
    - 关闭后隐藏连接线的类型警告效果（黑白相间 + 红色闪烁）
    - 默认为：开启
- 新增 端口右键菜单转换功能
    - 在任意节点的已有连接的输入或输出端口上点击右键弹出列表中选择对应选项，可以把该端口的连接一键转换为 XLinker 节点进行中继

### 20. 🪛 调整 `XMemoryCleanup` 内存显存资源占用清理节点
`♾️ Xz3r0/Workflow-Processing`
- 更改节点自定义组件的边框样式

### 21. 🛠️ 增强 `XPipe` 高级数据管道束节点
`♾️ Xz3r0/Workflow-Processing`
- 数据透传端口数量从 20 路升级到 50 路
- 新增 类型不兼容警告 开关
    - 关闭后隐藏连接线的类型警告效果（黑白相间 + 红色闪烁）
    - 默认为：开启
- 更改端口名称相关的自定义界面组件为 ComfyUI 原生控件
    - 因为动态端口和端口名称功能非常复杂并且 ComfyUI 的前端界面本身限制较多导致容易出现 Bug 继而使用原生控件来尽量减少节点界面 Bug 的出现

### 22. 🛠️ 增强 `XSeed` 种子值生成节点
`♾️ Xz3r0/Workflow-Processing`
- 种子值改为使用自定义控件管理：
    - 随机生成按钮
    - 手动输入种子值
    - 执行时随机 开关
    - 使用上次执行的种子 按钮
- 位数上限默认值从 20 改为 10

### 23. 🛠️ 增强 `XStringGet` 与 XDataHub 配套的 文本数据接收节点
`♾️ Xz3r0/XDataHub`
- 新增 空内容输出 None 开关
    - 开启时，没有内容时输出空值（None）；关闭时输出空字符串
    - 默认为：开启

### 24. 🛠️ 增强 `XStringGroup` 字符串组合节点
`♾️ Xz3r0/Workflow-Processing`
- 输入端口收到空值（None）时按空字符串处理，兼容上游节点关闭输出后的情况
- 新增 空内容输出 None 开关
    - 开启时，字符串为空输出空值（None）；关闭时输出空字符串
    - 默认为：开启

### 25. 🛠️ 增强 `XStringWrap` 字符串包装节点
`♾️ Xz3r0/Workflow-Processing`
- 启用输出 开关关闭时，从输出空字符串改为输出空值（None）
- 新增 空内容输出 None 开关
    - 开启时，文本为空输出空值（None）；关闭时输出空字符串
    - 默认为：开启

### 26. 🛠️ 增强 `XVideoSave` 视频保存节点
`♾️ Xz3r0/File-Processing`
- 更改文件的工作流元数据保存方式，更稳定可靠

### 27. 🛠️ 增强 `XWorkflowSave` 工作流保存节点
`♾️ Xz3r0/File-Processing`
- 兼容子图（嵌套图）中的工作流保存，子图内的 XWorkflowSave 节点现在也能正常工作

---

### 1. ⭐ Added `XPrimitiveCombo` Combo Selection Bridge Node
`♾️ Xz3r0/Workflow-Processing`
- Provides its own dropdown list; the selected option is output as text
- Usage: connect the COMBO output port to a target node's dropdown widget — the selection syncs to the target widget — and use the STRING output to pass the selected value downstream as text
- Suitable when you want to save the option as a string or pass it to other nodes

### 2. ⭐ Added `XController` Universal Control Components Node
`♾️ Xz3r0/Workflow-Processing`
- One node offering multiple manual control components, switchable via a dropdown:
    - Knob
    - Horizontal slider
    - Vertical fader
    - Toggle switch
    - Push button
    - XY pad

### 3. ⭐ Added `XAudioProcess` Audio Processing Node
`♾️ Xz3r0/Workflow-Processing`
- The audio processing features extracted from the `XAudioSave` node
- For workflows that only need audio processing without saving an audio file
- Selectable processing features:
    - Resampling (convert sample rate)
    - Compression
    - Normalization
    - Peak limiting
    - Full chain (the complete audio processing pipeline of the `XAudioSave` node)

### 4. ⭐ Added `XImagePreview` Image/Mask Preview Node
`♾️ Xz3r0/Workflow-Processing`
- Preview an image or mask
- Can execute normally without image or mask input (`None`) — the displayed image is simply not refreshed — and unlike ComfyUI's native image preview nodes, it does not raise an error
- With input, previews and passes the data through unchanged
- I originally designed `XImageCompare` to double as the image/mask preview node, but because `XImageCompare` has a custom frontend, its node size cannot be shrunk very small; some workflow scenarios still need a node with a smaller UI, so this node is more suitable

### 5. ⭐ Added `XKleinRefListConditioning` Multi-Reference Klein Conditioning Node
`♾️ Xz3r0/Workflow-Processing`
- Encodes a list of reference images into FLUX.2-klein reference conditioning and appends it to both positive and negative conditioning chains
- Images are processed in order; up to 50 reference frames

### 6. ⭐ Added `XListCreate` Data List Creator Node
`♾️ Xz3r0/Workflow-Processing`
- Packs connected inputs into a compact list (only connected values; empty ports are skipped)
- Outputs:
    - list (connected values in port order)
    - count (number of data items)
    - position record (which port each data item came from, for XListRestore)
- Pair with XListPull to split a list back into individual port data for separate use

### 7. ⭐ Added `XListPull` Data List Pull Node
`♾️ Xz3r0/Workflow-Processing`
- Splits a list into individual output ports (Data 1, Data 2, ...) — one port per data item
- Connect a list (from XListCreate or any other list) and use the count value to decide how many ports to show

### 8. ⭐ Added `XListRestore` Data List Restore Node
`♾️ Xz3r0/Workflow-Processing`
- Puts list data back into their original positions after batch processing
- Works with XListCreate: pack into a compact list → batch process → restore each data item to its original port position using the position record
- Unoccupied positions become empty (None), so downstream nodes reading by position stay aligned
- Usage example:
    A: XListCreate image data list → B: XImageResize resized image data → list input C: XListRestore, then connect A: XListCreate's slot map port to C: XListRestore's slot map port

### 9. ⭐ Added `XListToPipe` List-to-Pipe Node
`♾️ Xz3r0/Workflow-Processing`
- Packs a list into an XPipe bundle (a container that carries a whole group of data and names at once) so it can continue through XPipe family nodes
- List elements fill slots 1..N (up to 50); unfilled slots stay empty
- The count input decides how many slots the bundle has
- Connect the list data and count data from the `XListCreate` or `XListRestore` node to easily turn them into an XPipe bundle for use

### 10. ⭐ Added `XPipeGate` Pipe Bundle Gate Node
`♾️ Xz3r0/Workflow-Processing`
- A switch panel with up to 50 channels, each independently enabled or disabled
- Each channel can take its value from a connected XPipe bundle or from its own direct input; disabled channels output nothing
- xpipe_out always emits a valid bundle even without a bundle input

### 11. ⭐ Added `XPipeRecursive` Pipe Bundle Recursive Node
`♾️ Xz3r0/Workflow-Processing`
- Scans an XPipe bundle in your custom order and returns the first value found
- Write the order with dash-separated slot numbers (e.g. `1-3-5` or `50-1-2`); the first slot with a value wins

### 12. 🛠️ Enhanced & Fixed `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- Added drag-and-drop to canvas: drag media files (images, videos, audio; Lora excluded) from XDataHub onto an empty canvas area to auto-create the matching load node (XImageGet / XVideoGet / XAudioGet)
    - Toggle in the settings panel, default: Enabled
- Removed the automatic Lora scan at ComfyUI startup | Already shipped early in v2.5.2
- Fixed the interface freezing when executing workflows | Already shipped early in v2.5.2
- Fixed the settings panel redraw issue

### 13. 🛠️ Enhanced `XAnyToString` Any-to-String Node
`♾️ Xz3r0/Workflow-Processing`
- Added string preview — the converted text is now shown directly in the node UI

### 14. 🩹 Fixed `XAudioGet` Audio Receiver Node for XDataHub
`♾️ Xz3r0/XDataHub`
- Fixed decoding errors on some audio files

### 15. 🛠️ Enhanced `XAudioSave` Audio Save Node
`♾️ Xz3r0/File-Processing`
- Changed how audio files and workflow metadata are saved, for better reliability
    - WAV saving no longer depends on FFmpeg installed on the system
    - FLAC workflow metadata is no longer limited by system command length and is written completely
- FLAC supports common channel layouts only (mono, stereo, quad, 5.1, 7.1); unsupported layouts show a hint

### 16. 🛠️ Enhanced `XControlPanel` Control Panel Node
`♾️ Xz3r0/Workflow-Processing`
- Added ComfyUI version switching
    - Shows the current ComfyUI version
    - Switch to any official version (fetches release or dev data from the official ComfyUI GitHub repository) with one click
    - After switching, ComfyUI restarts and automatically tries to install dependencies
- Changed the border style of custom UI components

### 17. 🛠️ Enhanced `XImageCompare` Image & Mask A/B Comparison Node
`♾️ Xz3r0/Workflow-Processing`
- Added an upper limit for the display area size, so zooming no longer makes the preview area lag

### 18. 🛠️ Enhanced `XImageResize` Image Resize Node
`♾️ Xz3r0/Workflow-Processing`
- Added Skip on Empty toggle
    - When enabled, outputs None instead of an error if no input image is connected — handy for building optional branches with Gate nodes
    - Default: Disabled
    - The toggle also travels along the resize settings chain to downstream XImageResize nodes

### 19. 🛠️ Enhanced `XLinker` Data Passthrough Node
`♾️ Xz3r0/Workflow-Processing`
- Added type mismatch warning toggle
    - Disable to hide the link warning effect (black-and-white striped with red flashing)
    - Default: Enabled
- Added port right-click conversion: right-click an already-connected input or output port on any node, choose the option from the popup list, and the port's connection is converted into an XLinker node for relaying with one click

### 20. 🔧 Adjusted `XMemoryCleanup` Memory & VRAM Cleanup Node
`♾️ Xz3r0/Workflow-Processing`
- Changed the border style of custom UI components

### 21. 🛠️ Enhanced `XPipe` Advanced Pipe Bundle Node
`♾️ Xz3r0/Workflow-Processing`
- Passthrough ports upgraded from 20 to 50
- Added type mismatch warning toggle (hide the warning effect; default: Enabled)
- Changed port-name custom UI components to ComfyUI native controls
    - Because dynamic ports and port names are very complex and ComfyUI's frontend has many limitations that easily cause bugs, native controls are used to minimize node UI bugs

### 22. 🛠️ Enhanced `XSeed` Seed Value Node
`♾️ Xz3r0/Workflow-Processing`
- Seed value is now managed by a custom control:
    - Randomize button
    - Manual seed input
    - Random on execute toggle
    - Use last applied seed button
- Default digit limit changed from 20 to 10

### 23. 🛠️ Enhanced `XStringGet` Text Receiver Node for XDataHub
`♾️ Xz3r0/XDataHub`
- Added None on Empty toggle
    - Enabled: outputs None when there is no content; Disabled: outputs an empty string
    - Default: Enabled

### 24. 🛠️ Enhanced `XStringGroup` String Group Node
`♾️ Xz3r0/Workflow-Processing`
- Input ports receiving None are now treated as empty strings, compatible with upstream nodes that output None when disabled
- Added None on Empty toggle
    - Enabled: empty strings output None; Disabled: output empty strings
    - Default: Enabled

### 25. 🛠️ Enhanced `XStringWrap` String Wrap Node
`♾️ Xz3r0/Workflow-Processing`
- When the output enable toggle is off, output is now None instead of an empty string
- Added None on Empty toggle
    - Enabled: empty text outputs None; Disabled: outputs an empty string
    - Default: Enabled

### 26. 🛠️ Enhanced `XVideoSave` Video Save Node
`♾️ Xz3r0/File-Processing`
- Changed how file workflow metadata is saved, for better reliability

### 27. 🛠️ Enhanced `XWorkflowSave` Workflow Save Node
`♾️ Xz3r0/File-Processing`
- Compatible with subgraphs — XWorkflowSave nodes inside nested subgraphs now work correctly

</details>

---

## 🎉 v2.5.1

<details>

### 1. 🩹 修复 `XWorkflowSave` 工作流元数据 JSON 保存节点
`♾️ Xz3r0/File-Processing`
- 修复工作流队列（执行 2 次或更多）错误

---

### 1. 🩹Fixed `XWorkflowSave` Workflow Metadata JSON Save Node
`♾️ Xz3r0/File-Processing`
- Fixed workflow queue error (executed 2 or more times)

</details>

---

## 🎉 v2.5.0

<details>

### 1. ⭐ 新增 `XControlPanel` 控制面板节点
`♾️ Xz3r0/Workflow-Processing`
- 该节点主要提供手动激活的功能
- 当前包含功能：
    - 重启 ComfyUI

### 2. ⭐ 新增 `XLinker` 数据透传节点
`♾️ Xz3r0/Workflow-Processing`
- 与知名的 Set/Get 节点用法大致相同
    - 主要区别是 XLinker 需要手动进行端口链接，这是我的设计决定，因为 Set/Get 节点自动连接方式有些弊端
- 输入和输出数据透传端口
    - 当输入端口更改了数据类型，其对应的输出端口不会自动断开其连接线，而是出现警告效果（连接线变为黑白相间以及边缘红色闪烁）
- 文本输入框
- 标题同步 按钮
    - 启用时，自动将文本输入框内的内容作为节点的标题名称
    - 默认为：关闭
    - 按钮状态保存在工作流中
- 端口名称同步 按钮
    - 启用时，自动将文本输入框内的内容作为节点的输入和输出端口名称
    - 默认为：关闭
    - 按钮状态保存在工作流中
- 隐藏端口连接线 按钮
    - 不隐藏（默认）
    - 仅隐藏 接收端口（左）连接线
    - 仅隐藏 输出端口（右）连接线
    - 全部隐藏
    - 按钮状态保存在工作流中
- 连接线高亮 按钮
    - 连接线变为 5 段彩色
    - 默认为：关闭
    - 按钮状态不会保存
        - 因为彩色效果会增加页面性能消耗，这是用来找问题的临时效果功能

### 3. ⭐ 新增 `XPipe` 高级数据管道束节点
`♾️ Xz3r0/Workflow-Processing`
- 可能是 ComfyUI 目前（相对）最复杂的管道束节点
- 与经典的 管道束节点 用法大致相同
- 将 20 个透传输入输出端口的数据与名称进行打包传递的管道束端口
    - 用于 XPipe 节点之间相互连接传递数据
    - xpipe_in（接收）和 xpipe_out（发送）管道束端口
- 20 个动态增减（视觉）的数据透传输入输出端口
    - 端口在连接时端口名称自动命名
        - 端口通过连接线进行连接时，会进行一次自动端口名称同步，该端口名称会同步为所连接的上游节点端口名称
    - 支持连接 xpipe_in，以实现多个 XPipe 节点的管道束集合到单个 XPipe 节点进行分发
    - 当输入端口更改了数据类型，其对应的输出端口不会自动断开其连接线，而是出现警告效果（连接线变为黑白相间以及边缘红色闪烁）
- 20 个数据透传端口对应的名称输入栏
    - 端口名称会自动同步对应的输入栏内容
    - 输入栏手动输入的内容优先级高于自动命名
    - 清空输入栏内容会退回自动命名
- 隐藏管道束端口连接线 按钮
    - 不隐藏（默认）
    - 仅隐藏 xpipe_in 端口（左）连接线
    - 仅隐藏 xpipe_out 端口（右）连接线
    - 全部隐藏
    - 按钮状态保存在工作流中
- 隐藏 20 个端口连接线 按钮
    - 不隐藏（默认）
    - 仅隐藏 接收端口（左）连接线
    - 仅隐藏 输出端口（右）连接线
    - 全部隐藏
    - 按钮状态保存在工作流中
- 刷新 按钮
    - 如果上游节点端口名称在已连接端口后进行了修改，导致名称不一致，可以使用刷新按钮进行手动同步
- 目前 XPipe 的节点界面并非我设想的最好的方案（主要是端口名称显示和名称输入栏部分），因为 ComfyUI 的前端界面对自定义交互组件的限制和缺陷导致我原本设想的方案会出现一些无法解决的视觉问题，当前的节点界面为兼容性的妥协方案，效率会差一些，希望将来能实现我原本的方案☹️

### 4. 🛠️ 增强和修复 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 新增 主题
    - 跟随 ComfyUI
        - 大体上配色接近 ComfyUI，但某些组件的颜色不完全准确一致，因为组件和颜色变量太多，我懒得改🤣
        - 让 XDataHub 以及 相关配套节点与 ComfyUI 视觉上更加统一
- ComfyUI 设置面板 Xz3r0 扩展设置页中现在使用 2 个开关分别控制 是否启用 XDataHub 以及 入口按钮显示
- 修复和优化一些小问题

### 5. 🛠️ 增强 `XImageCompare` 图像和遮罩 A/B 对比节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 实时预览功能
    - 也就是采样器节点在生成图片过程中显示的阶段性预览图
        - 现在把你的注意力全部都放在 XImageCompare !😍
- 自定义界面组件颜色从沿用 XDataHub 主题颜色改为沿用 ComfyUI 主题颜色

### 6. 🪛 调整 `XImageResize` 图像缩放节点
`♾️ Xz3r0/Workflow-Processing`
- 分类改为工作流处理 `♾️ Xz3r0/Workflow-Processing`

### 7. 🛠️ 增强 `XMaskEditor` 遮罩编辑器
`♾️ Xz3r0/XDataHub - XImageGet`
- 新增 遮罩区域 反色效果显示按钮
    - 仅视觉显示，不影响实际选择应用的遮罩颜色

### 8. 🛠️ 增强 `XMemoryCleanup` 内存显存资源占用清理节点
`♾️ Xz3r0/Workflow-Processing`
- 更新 文本和说明描述
- 新增 手动清理按钮
    - 3 种清理功能
        - 清理所有模型
        - 清理工作流节点结果缓存
        - 清理所有模型 + 清理工作流节点结果缓存
    - 与 `ComfyUI-Manager` 的手动清理按钮等效

### 9. 🪛 调整 `XStringGet` 与 XDataHub 配套的 文本数据接收节点
`♾️ Xz3r0/XDataHub`
- 无内容时输出改为 `None`
    - 以兼容 XAnyGate10 的递归功能判断（递归判断基于端口数据是否为：None）

### 10. 🩹 修复 其他节点
- 修复部分节点在 `Nodes 2.0` 的界面显示问题
    - 我现在并不使用 Nodes 2.0 也不会专门对 2.0 进行节点测试
    - 2.0 直到目前性能依然很差，问题依然不少，并且 2.0 的架构与 1.0 不一样，对于界面中拥有自定义组件的节点有时对于某些问题需要写 2 套代码分别处理 1.0 和 2.0，这简直就是折磨
- 修复部分节点的小问题

---

### 1. ⭐ Added `XControlPanel` Control Panel Node
`♾️ Xz3r0/Workflow-Processing`
- This node primarily provides manually triggered functionality
- Current features:
    - Restart ComfyUI

### 2. ⭐ Added `XLinker` Data Passthrough Node
`♾️ Xz3r0/Workflow-Processing`
- Usage is largely similar to the well-known Set/Get nodes
    - The key difference is that XLinker requires manual port linking — this is my design decision, as the auto-connect approach of Set/Get nodes has certain drawbacks
- Input and output data passthrough ports
    - When an input port changes its data type, the corresponding output port does not automatically disconnect its link, but instead displays a warning effect (the link turns black-and-white striped with a red flashing border)
- Text input field
- Title Sync button
    - When enabled, automatically uses the content of the text input field as the node's title
    - Default: Disabled
    - Button state is saved in the workflow
- Port Name Sync button
    - When enabled, automatically uses the content of the text input field as the node's input and output port names
    - Default: Disabled
    - Button state is saved in the workflow
- Hide Port Links button
    - Don't hide (default)
    - Hide only input port (left) links
    - Hide only output port (right) links
    - Hide all
    - Button state is saved in the workflow
- Link Highlight button
    - Links become 5-segment colored
    - Default: Disabled
    - Button state is not saved
        - Because the colorful effect increases page performance consumption; this is a temporary diagnostic feature for troubleshooting

### 3. ⭐ Added `XPipe` Advanced Data Pipe Bundle Node
`♾️ Xz3r0/Workflow-Processing`
- Possibly the most complex pipe bundle node currently (relatively) available in ComfyUI
- Usage is largely similar to classic pipe bundle nodes
- Pipe bundle ports that package and transmit the data and names of 20 passthrough input/output ports
    - Used for connecting and transferring data between XPipe nodes
    - xpipe_in (receive) and xpipe_out (send) pipe bundle ports
- 20 dynamically expanding/collapsing (visual) data passthrough input/output ports
    - Port names are auto-named upon connection
        - When a port is connected via a link, an automatic port name sync occurs, and the port name syncs to the connected upstream node's port name
    - Supports connecting to xpipe_in, enabling multiple XPipe nodes' pipe bundles to be aggregated into a single XPipe node for distribution
    - When an input port changes its data type, the corresponding output port does not automatically disconnect its link, but instead displays a warning effect (the link turns black-and-white striped with a red flashing border)
- 20 name input fields corresponding to the data passthrough ports
    - Port names automatically sync with the corresponding input field content
    - Manually entered content in the input fields takes priority over auto-naming
    - Clearing the input field content falls back to auto-naming
- Hide Pipe Bundle Port Links button
    - Don't hide (default)
    - Hide only xpipe_in port (left) links
    - Hide only xpipe_out port (right) links
    - Hide all
    - Button state is saved in the workflow
- Hide 20 Port Links button
    - Don't hide (default)
    - Hide only input port (left) links
    - Hide only output port (right) links
    - Hide all
    - Button state is saved in the workflow
- Refresh button
    - If upstream node port names have changed after ports were connected, causing name inconsistencies, use the refresh button for manual synchronization
- The current XPipe node interface is not the ideal solution I envisioned (mainly the port name display and name input field sections), because limitations and deficiencies in ComfyUI's frontend for custom interactive components caused some unsolvable visual issues with my originally planned approach. The current node interface is a compromise for compatibility, with somewhat lower efficiency. I hope to realize my original design in the future ☹️

### 4. 🛠️ Enhanced & Fixed `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- Added Theme
    - Follow ComfyUI
        - The color scheme generally matches ComfyUI, though some component colors may not be perfectly consistent — there are too many components and color variables, and I'm too lazy to adjust them all 🤣
        - Makes XDataHub and its related companion nodes visually more unified with ComfyUI
- In the Xz3r0 extension settings panel of ComfyUI, there are now two separate toggles to control whether XDataHub is enabled and whether the entry button is displayed
- Fixed and optimized various minor issues

### 5. 🛠️ Enhanced `XImageCompare` Image & Mask A/B Comparison Node
`♾️ Xz3r0/Workflow-Processing`
- Added real-time preview feature
    - i.e., the intermediate preview images displayed by sampler nodes during image generation
        - Now focus all your attention on XImageCompare! 😍
- Custom UI component colors now follow the ComfyUI theme colors instead of the XDataHub theme colors

### 6. 🪛 Adjusted `XImageResize` Image Resize Node
`♾️ Xz3r0/Workflow-Processing`
- Category changed to Workflow-Processing `♾️ Xz3r0/Workflow-Processing`

### 7. 🛠️ Enhanced `XMaskEditor` Mask Editor
`♾️ Xz3r0/XDataHub - XImageGet`
- Added mask area invert color display button
    - Visual display only, does not affect the actual mask color applied

### 8. 🛠️ Enhanced `XMemoryCleanup` Memory & VRAM Resource Cleanup Node
`♾️ Xz3r0/Workflow-Processing`
- Updated text and descriptions
- Added manual cleanup button
    - 3 cleanup functions
        - Clear all models
        - Clear workflow node result cache
        - Clear all models + Clear workflow node result cache
    - Equivalent to `ComfyUI-Manager`'s manual cleanup button

### 9. 🪛 Adjusted `XStringGet` Text Data Receiver Node for XDataHub
`♾️ Xz3r0/XDataHub`
- Output when empty changed to `None`
    - For compatibility with XAnyGate10's recursive function detection (recursive detection is based on whether the port data is: None)

### 10. 🩹 Fixed Other Nodes
- Fixed display issues in `Nodes 2.0` interface for some nodes
    - I'm not currently using Nodes 2.0, nor do I plan to run dedicated node tests for it
    - Performance in 2.0 is still pretty poor so far, and there are quite a few lingering issues. On top of that, since 2.0 has a completely different architecture from 1.0, nodes with custom components in the UI sometimes require maintaining two separate codebases to handle the same issues. It’s absolutely torture.
- Fixed minor issues in some nodes

</details>

---

## 🎉 v2.4.0

> [!WARNING]
> - 基于对旧版本的兼容性，v2.4.0 版本会在 ComfyUI 完全启动后会自动修改和迁移 XDataHub 数据库中的部分旧数据（随机生成的文件唯一性哈希值）至新数据（完全固定的文件唯一性哈希值）
> - 由于之前使用的是 随机生成的文件唯一性哈希值（唯一性哈希值可以理解为用于定位文件的身份证）保存到数据库中，如果用户删除数据库文件或者使用 完全重建索引 功能建立新的数据库，XDataHub 会再次给所有文件生成一个新的随机哈希值，导致相关功能或工作流的 `X*Get` 节点找不到之前的文件（哈希值不相同了），本次更新将随机改为固定哈希值就是为了解决这个遗留问题
> - 自动修改和迁移属于兼容旧版本数据库的功能，任何重建数据库的动作都会破坏自动修改和迁移的兼容（因为新的数据库没有了旧的随机生成的哈希值），但是重建能够让数据库从新开始使用完全固定的文件唯一性哈希值来建立
> - 重建数据库的代价直观的体现是：旧版本工作流中的 `X*Get` 节点会显示文件数据丢失（之前保存到节点的是随机性哈希值），已收藏的文件和 Lora 自定义数据丢失（与节点同样情况）。需要用户重新为工作流中的 `X*Get` 节点重新加载文件、重新收藏文件、重新编辑保存 Lora 自定义信息
> - 推荐先备份工作流文件和记录之前保存的 Lora 信息，然后在新版本 v2.4.0 中使用 完全重建索引（或手动删除旧的数据库文件）从新开始
> - 如果不出意外，从这个版本开始，数据库采用新的 完全固定的文件唯一性哈希值 以后应该不会再有改动了

> [!WARNING]
> - For backward compatibility with older versions, v2.4.0 will automatically modify and migrate some old data (randomly generated file uniqueness hash values) in the XDataHub database to new data (static file uniqueness hash values) after ComfyUI fully starts up.
> - Previously, randomly generated file uniqueness hash values (the uniqueness hash can be understood as the file's ID card used to locate files) were saved in the database. If the user deleted the database file or used the "Rebuild Index" function to create a new database, XDataHub would generate a new random hash value for all files again, causing related features or `X*Get` nodes in workflows to lose track of previously referenced files (hash values no longer match). This update changes from random to static hash values precisely to solve this legacy issue.
> - The automatic modification and migration is a backward-compatible feature for older database versions. Any action that rebuilds the database will break this compatibility (since the new database no longer contains the old randomly generated hash values), but rebuilding allows the database to start fresh and fully use static file uniqueness hash values.
> - The cost of rebuilding the database is directly reflected as: `X*Get` nodes in older workflow files will show that file data is lost (the previously saved random hash values were stored in the nodes), and favorited files and Lora custom data will be lost (same situation as the nodes). Users will need to reload files for `X*Get` nodes in their workflows, re-favorite files, and re-edit/save Lora custom information.
> - It is recommended to back up workflow files and record previously saved Lora information, then use "Rebuild Index" (or manually delete the old database files) in the new version v2.4.0 to start fresh.
> - Barring unforeseen issues, starting from this version, once the database adopts the new static file uniqueness hash values, there should be no further changes.

<details>

### 1. 🛠️ 增强 `XMaskEditor` 遮罩编辑器
`♾️ Xz3r0/XDataHub - XImageGet`
- 新增油漆桶（填充）工具，点击图像区域可将相连的同色区域填充为当前选定的颜色
    - 与画笔工具共用颜色
    - 填充区域颜色容差值调整滑块
- 橡皮擦新增图层勾选开关
    - 橡皮擦使用时会清除已勾选的图层内容：
        - 画笔（油漆桶）
        - 遮罩
    - 默认为：全部勾选（即默认清除全部图层）

### 2. 🛠️ 增强、调整和修复 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 将文件数据库中保存的文件唯一性哈希值从原来的随机生成改为完全基于文件的路径（包含名称）来生成固定哈希值，避免使用数据库重建功能后文件引用丢失
- 新增媒体文件（图片、视频、音频）和 Lora 文件的收藏功能
    - 收藏状态持久化保存到数据库中
    - 顶部功能栏（排序按钮的右侧）新增 已收藏文件视图切换按钮 `⭐`
        - 不同类型文件的已收藏视图打开状态为独立
    - 文件卡片上方提供收藏按钮，点击按钮可对文件进行 收藏 或 取消收藏
- 搜索功能从原来的搜索当前分页改为搜索当前目录（含子目录）
    - 搜索结果全部显示在窗口中，多文件保持分页
- 排序功能新增文件大小排序选项
- 鼠标悬停在 文件夹 名称区域上时，完整显示文件夹的名称、大小、文件数量
- 文件卡片上的特殊信息（胶囊形状）支持鼠标悬停显示提示信息（tooltip）
- 优化鼠标悬停提示信息的整体视觉效果
- 目录树的外观优化和调整
- 设置面板中的默认打开布局新增 上次的位置 选项
    - 布局选择：居中、靠左、靠右、最大化时，XDataHub 的窗口在浏览器页面刷新后总是按照选择的布局位置来显示
    - 现在默认为：上次的位置
        - 如果用户是第一次使用 XDataHub，窗口位置会自动回退到居中
- 设置面板中的图片和视频缓存缩略图功能从原先 1 个开关分离为 2 个开关分别控制
    - 图片缓存缩略图
    - 视频缓存缩略图
    - 两者均默认为：关闭
    - 因为只有视频的缓存缩略图生成会使用 `FFmpeg`，而图片不需要，原先的 1 个开关同时控制不够灵活。
- 设置面板中新增清除所有缩略图缓存功能
    - 刷新按钮不再同时清理缩略图缓存
- 移除将当前选择的文件分类写入网页地址后缀的功能
    - 这个功能原本是为了让 XDataHub 可以支持使用浏览器的 后退/前进 来控制标签页，但是现在我认为此功能不是必要并且有一定侵入性
- 修复全屏预览切换文件时滚动条定位问题
- 其他优化和问题修复

### 3. 🩹 修复 `XLoraGet` 与 XDataHub 配套的 Lora 数据接收和加载节点
`♾️ Xz3r0/XDataHub`
- 修复输入框无法正常响应鼠标滚轮滚动的问题

---

### 1. 🛠️ Enhanced `XMaskEditor` Mask Editor
`♾️ Xz3r0/XDataHub - XImageGet`
- Added paint bucket (flood fill) tool — clicking on the image area fills connected regions of the same color with the currently selected color
    - Shares color settings with the brush tool
    - Color tolerance adjustment slider for the fill region
- Added layer checkboxes for the eraser
    - The eraser clears the content of checked layers when used:
        - Brush (Paint Bucket)
        - Mask
    - Default: All checked (i.e., clears all layers by default)

### 2. 🛠️ Enhanced, Adjusted & Fixed `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- Changed the file uniqueness hash value stored in the file database from randomly generated to static, based on the file path (including name), preventing file reference loss after using the database rebuild function
- Added favorites for media files (images, videos, audio) and Lora files
    - Favorite status is persisted in the database
    - Added a Favorited Files view toggle button `⭐` in the top function bar (to the right of the sort button)
        - The favorited view open state is independent for different file types
    - Favorite button above file cards — click to favorite or unfavorite a file
- Search now scans the current directory (including subdirectories) instead of only the current page
    - All search results are displayed in the window, with pagination preserved for multiple files
- Added file size as a new sort option
- Hovering over the folder name area now fully displays the folder's name, size, and file count
- Special info capsules on file cards now show tooltips on hover
- Improved the visual appearance of hover tooltips overall
- Directory tree visual improvements and adjustments
- Added a "Last Position" option to the default open layout setting in the settings panel
    - When a layout is selected (Center, Left, Right, Maximized), XDataHub's window always displays at the chosen layout position after a browser page refresh
    - Now defaults to: Last Position
        - If the user is using XDataHub for the first time, the window position automatically falls back to Center
- The image and video cached thumbnail feature in the settings panel is now split into two separate toggles
    - Image cached thumbnails
    - Video cached thumbnails
    - Both default: Disabled
    - This is because only video cached thumbnail generation uses `FFmpeg`, while images do not — the previous single toggle controlling both was not flexible enough
- Added a "Clear All Thumbnail Cache" feature in the settings panel
    - The refresh button no longer also clears the thumbnail cache
- Removed the feature that wrote the currently selected file category to the URL hash
    - This feature was originally intended to let XDataHub support using the browser's back/forward buttons to control tabs, but is now considered unnecessary and somewhat intrusive
- Fixed scrollbar positioning when switching files in fullscreen preview
- Other optimizations and bug fixes

### 3. 🩹 Fixed `XLoraGet` Lora Data Receiver & Loader Node for XDataHub
`♾️ Xz3r0/XDataHub`
- Fixed an issue where the input field did not properly respond to mouse wheel scrolling

</details>

---

## 🎉 v2.3.0

<details>

### 1. 🛠️ 增强 `XImageCompare` 图像和遮罩 A/B 对比节点
`♾️ Xz3r0/Workflow-Processing`
- 滑动对比 新增 横向 与 竖向 的切换方向按钮
- 乒乓混合 现在可以选择 4 种不同的循环曲线
    - 正弦（平滑，默认使用）
    - 缓出（两端保持时间略微加长，过程略微缩短）
    - 保持（两端保持时间加长，过程缩短）
    - 长保持（两端保持时间更长，过程更短）
- 右上角添加 画布滚动 开关按钮
    - 开启时，鼠标指针在图像区域可以直接使用鼠标滚轮控制上方的数值滑块
    - 关闭时，鼠标滚轮正常缩放 ComfyUI 画布界面
    - 默认为：关闭

### 2. 🛠️ 增强 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 音频文件全屏预览里的超过 100% 的音量增强功能改为用 锁定按钮 来决定是否开启
    - 默认为：关闭

### 3. 🛠️ 增强 `XAudioGet` 与 XDataHub 配套的 音频数据接收节点
`♾️ Xz3r0/XDataHub`
- 将浏览器原生音频播放组件改为使用自定义播放组件
    - 音频波形进度条
    - 支持超过 100% 的音量增强功能（锁定按钮）
        - 默认为：关闭
- 新增 循环播放 开关按钮
    - 默认为：关闭

### 4. 🛠️ 增强 `XVideoGet` 与 XDataHub 配套的 视频数据接收节点
`♾️ Xz3r0/XDataHub`
- 将浏览器原生视频播放控制组件改为使用自定义播放控制组件
    - 支持超过 100% 的音量增强功能（锁定按钮）
        - 默认为：关闭
- 新增 循环播放 开关按钮
    - 默认为：关闭

### 5. 🪛 调整 `X*Get` 所有 XDataHub 配套系列节点
`♾️ Xz3r0/XDataHub`
- 现在当节点界面中没有滚动条的情况下，鼠标悬停在节点界面中可以正常使用鼠标滚轮缩放 ComfyUI 画布界面
    - `XStringGet` 和 `XLoraGet` 这两个节点界面中出现滚动条时仍然可以正常用鼠标滚轮来控制滚动条

---

### 1. 🛠️ Enhanced `XImageCompare` Image & Mask A/B Comparison Node
`♾️ Xz3r0/Workflow-Processing`
- Slide Comparison now has a direction toggle button (Horizontal / Vertical)
- Ping-Pong Blend now supports 4 different cycle curves
    - Sine (smooth, default)
    - Eased (slightly longer hold at both ends, slightly shorter transition)
    - Hold (longer hold at both ends, shorter transition)
    - Long Hold (even longer hold at both ends, even shorter transition)
- Added Canvas Scroll toggle button in the top-right corner
    - When enabled, hovering over the image area lets you control the slider values above with the mouse wheel
    - When disabled, the mouse wheel zooms the ComfyUI canvas normally
    - Default: Disabled

### 2. 🛠️ Enhanced `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- The volume boost (>100%) feature in fullscreen audio preview now uses a lock button to enable/disable
    - Default: Disabled

### 3. 🛠️ Enhanced `XAudioGet` Audio Receiver Node for XDataHub
`♾️ Xz3r0/XDataHub`
- Replaced the browser's native audio player with a custom audio player component
    - Audio waveform progress bar
    - Supports volume boost beyond 100% (lock button)
        - Default: Disabled
- Added Loop Playback toggle button
    - Default: Disabled

### 4. 🛠️ Enhanced `XVideoGet` Video Receiver Node for XDataHub
`♾️ Xz3r0/XDataHub`
- Replaced the browser's native video player controls with custom video player controls
    - Supports volume boost beyond 100% (lock button)
        - Default: Disabled
- Added Loop Playback toggle button
    - Default: Disabled

### 5. 🔧 Adjusted `X*Get` — All XDataHub Companion Series Nodes
`♾️ Xz3r0/XDataHub`
- When the node UI has no scrollbar, hovering over the node area now allows the mouse wheel to zoom the ComfyUI canvas normally
    - `XStringGet` and `XLoraGet` — when scrollbars appear in these nodes, the mouse wheel still scrolls the scrollbar as expected

</details>

---

## 🎉 v2.2.0

<details>

### 1. ⭐ 新增 `XImageCompare` 图像和遮罩 A/B 对比节点
`♾️ Xz3r0/Workflow-Processing`
- 支持输入图像和遮罩（可选输入端口）并透传输出
    - 无输入时其对应的输出端口将输出空值 `None`
- 4 种对比方式
    - 滑动对比
        - 控制滑块左右过渡对比
    - 聚光对比
        - 圆形区域对比，可调整圆形大小
    - 混合对比
        - 透明度对比
    - 乒乓混合
        - 自动循环的透明度对比，可调整速度
- 显示 A/B 分辨率
    - 如果进行对比的两个图像或遮罩分辨率不一致时会在中间显示红色圆点，一致时为绿色圆点
- 保存输入的图片到 `output/XImageCompare` 切换开关
    - 关闭时图像保存到 ComfyUI 默认的临时缓存文件夹，开启后文件保存到 `output/XImageCompare`
        - 开启后，只要其文件不被删除，即使重启浏览器或 ComfyUI，也可以让对比预览的图片能重新显示在节点界面中而不丢失。
    - 默认为：关闭
- 交换 A/B
    - 交换 A 和 B 在节点的显示和输出位置
    - 默认为：关闭
- 非 ComfyUI 原生的组件的颜色基于 XDataHub 所使用的主题颜色

### 2. 🛠️ 增强和调整以及修复 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 明亮和暗黑双主题配色已改为贴近 Airbnb 网站风格
    - 感谢 `VoltAgent/awesome-design-md` Github 项目提供的文件作为参考🙏
- 所有和 XDataHub 配套的节点的界面组件也已经同步主题配色
- 新增 目录树栏宽度拉伸功能
- 新增 顶部刷新按钮的正在刷新时的图标旋转动画
- 设置面板中的 贴边隐藏（滑出）功能设置从原先的持久化保存在浏览器里改为保存到 XDataHub 的配置文件中
- 媒体卡片显示的文件日期精确到秒
- 修复 XDataHub 的主题配色和语言切换不同步
- 修复音频文件卡片缺少文件日期

### 3. 🛠️ 增强 `XMaskEditor` 遮罩编辑器
`♾️ Xz3r0/XDataHub - XImageGet`
- 鼠标悬停在滑块拉条上时可以使用滚轮调整数值
- 画笔和橡皮大小将按照图片尺寸自动设置数值范围
- 画笔圆圈边缘线条从黑白改为反色，移除旋转动画
- 画笔颜色、遮罩颜色、边缘硬度、颜色和遮罩透明度的值，现在会半持久化保存到浏览器中，直到浏览器关闭

---

### 1. ⭐ Added `XImageCompare` Image & Mask A/B Comparison Node
`♾️ Xz3r0/Workflow-Processing`
- Supports image and mask inputs (optional input ports) with passthrough output
    - When no input is provided, the corresponding output port outputs `None`
- 4 comparison modes
    - Slide Comparison
        - Control slider left/right transition comparison
    - Spotlight Comparison
        - Circular area comparison with adjustable circle size
    - Blend Comparison
        - Opacity comparison
    - Ping-Pong Blend
        - Auto-cycling opacity comparison with adjustable speed
- Displays A/B resolution
    - Red dot in the center if the two images or masks being compared have different resolutions, green dot if they match
- Save input images to `output/XImageCompare` toggle switch
    - When Disabled, images are saved to ComfyUI's default temp cache folder; when on, files are saved to `output/XImageCompare`
        - When enabled, as long as the files are not deleted, the comparison preview images will reappear in the node UI even after restarting the browser or ComfyUI
    - Default: Disabled
- Swap A/B
    - Swaps the display and output positions of A and B in the node
    - Default: Disabled
- The color scheme for non-native ComfyUI components follows the XDataHub theme.

### 2. 🛠️ Enhanced, Adjusted & Fixed `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- Light and dark theme colors updated to closely match the Airbnb website style
    - Thanks to the `VoltAgent/awesome-design-md` GitHub project for providing reference files 🙏
- All companion node UI components synced with the theme colors
- Added folder tree column width resizing
- Added spinning icon animation for the top refresh button when refreshing
- The Edge Hide (Slide Out) setting in the settings panel is now saved to XDataHub's configuration file instead of persisted in the browser
- Media card file dates now display precise to the second
- Fixed theme color and language switching not syncing in XDataHub
- Fixed missing file date on audio file cards

### 3. 🛠️ Enhanced `XMaskEditor` Mask Editor
`♾️ Xz3r0/XDataHub - XImageGet`
- Mouse scroll wheel can now adjust slider values when hovering over the slider track
- Brush and eraser sizes now automatically set their value range based on image dimensions
- Brush circle outline changed from black/white to inverted color, removed rotation animation
- Brush color, mask color, edge hardness, color and mask opacity values are now semi-persisted in the browser until the browser is closed

</details>

---

## 🎉 v2.1.1

<details>

### 1. 🩹 修复和调整 `XImageGet`
`♾️ Xz3r0/XDataHub`
- 修复 遮罩维度
- 调整 遮罩不再合并到图像中

### 2. 🪛 调整 `XMaskEditor` 遮罩编辑器
`♾️ Xz3r0/XDataHub - XImageGet`
- 编辑时遮罩固定以 75% 透明度进行显示
- 遮罩透明度（滑动拉条）默认值从 75% 改为 100%
    - 最终保存的遮罩透明度为 遮罩透明度（滑动拉条）的数值

---

### 1. 🩹 Fixed & Adjusted `XImageGet`
`♾️ Xz3r0/XDataHub`
- Fixed mask tensor dimensions
- Adjusted mask no longer merged into image

### 2. 🪛 Adjusted `XMaskEditor`
`♾️ Xz3r0/XDataHub - XImageGet`
- Mask layer always rendered at 75% opacity during editing
- Mask opacity slider default changed from 75% to 100%
    - Final exported mask opacity is controlled by the slider value

</details>

---

## 🎉 v2.1.0

<details>

### 1. 🛠️ 增强和调整 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- 新增 FFmpeg 缓存缩略图 功能
    - 调用用户系统中安装的 `FFmpeg` 生成图片和视频的缓存缩略图
    - XDataHub 设置面板中添加对应的开关按钮和检测 FFmpeg 的文字提示
        - 默认为：关闭
    - 如果没有在系统中安装 FFmpeg 并配置到系统环境（PATH），此功能不可用
        - 与 XAudioSave 和 XVideoSave 节点一样需要依赖系统中的 FFmpeg 才能正常工作
- 新增 悬停时定位节点 功能
    - 在节点发送栏，鼠标悬停在节点列表里的节点名称上时，网页画布视角会自动定位到当前页面中对应的节点位置
    - 如果节点不在当前页面（比如在其他子图中）则不会自动定位
    - XDataHub 设置面板中添加对应的开关按钮和延时设置
        - 默认为：关闭
        - 防抖延迟 (ms)
            - 悬停多久才会开始移动视角进行定位
            - 默认为：300ms
- 调整 图片和视频的卡片中显示的文件分辨率到全屏预览中，且仅对当前预览的文件显示分辨率
    - 原先直接显示的方式会需要读取整页里所有文件的分辨率信息，从而导致卡顿

### 2. 🪛 调整和修复 `XMaskEditor` 遮罩编辑器
`♾️ Xz3r0/XDataHub - XImageGet`
- 遮罩透明度默认值从 50% 改为 75%
- 移除 颜色和遮罩的透明度文本中错误遗留的"预览"一词

### 3. 🩹 修复 `XImageResize` 图片缩放节点
`♾️ Xz3r0/File-Processing`
- 修复 使用 Lanczos 插值算法时，遮罩没有正确处理的问题

### 未来计划
- XDataHub 界面统一为 Vercel 或其他设计风格和配色
    - 让界面整体风格更加一致

### 部分已知问题
- 开启 FFmpeg 生成图片和视频的缓存缩略图功能后，浏览器不支持预览的格式或编码的媒体文件的卡片没有显示不支持的标识
- 更改 ComfyUI 界面语言时，XDataHub 和配套节点界面可能没有正确改变
    - 现在需要刷新一次网页
- 更改 XDataHub 主题（浅色和深色）窗口标题栏可能没有正确改变
    - 现在需要刷新一次网页
- 扩展 XFitView 自动适应视图功能在某些场景下可能会失效

---

### 1. 🛠️ Enhanced & Adjusted `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- Added FFmpeg cached thumbnails
    - Uses `FFmpeg` installed on the user's system to generate cached thumbnails for images and videos
    - Added corresponding toggle button and FFmpeg detection status text in XDataHub settings panel
        - Default: Disabled
    - This feature is unavailable if FFmpeg is not installed and configured in the system environment (PATH)
        - Depends on FFmpeg in the system, just like the XAudioSave and XVideoSave nodes
- Added hover-to-locate node feature
    - When hovering over a node name in the node list of the send panel, the canvas view automatically pans to the corresponding node position on the current page
    - Will not auto-locate if the node is not on the current page (e.g., in another subgraph)
    - Added corresponding toggle button and delay setting in the XDataHub settings panel
        - Default: Disabled
        - Debounce delay (ms)
            - How long to wait before starting to pan the view for locating
            - Default: 300ms
- Adjusted file resolution display: moved from media cards to fullscreen preview, now only shows resolution for the currently previewed file
    - The previous approach read resolution info for all files on the page, causing lag

### 2. 🪛 Adjusted and fixed `XMaskEditor` Mask Editor
`♾️ Xz3r0/XDataHub - XImageGet`
- The default mask opacity is changed from 50% to 75%
- Removed the erroneously leftover word "Preview" from the color and mask opacity text

### 3. 🩹 Fixed `XImageResize` Image Resize Node
`♾️ Xz3r0/File-Processing`
- Fixed an issue where masks were not handled correctly when using the Lanczos interpolation algorithm

### Future Plans
- Unify XDataHub UI with Vercel or other design style and color scheme
    - For a more consistent overall interface look

### Known Issues
- After enabling FFmpeg cached thumbnails, media cards with formats or encodings unsupported by the browser for preview do not show an unsupported indicator
- Changing the ComfyUI interface language may not properly update the XDataHub and companion node interfaces
    - A page refresh is currently required
- Changing the XDataHub theme (light/dark) may not properly update the window title bar
    - A page refresh is currently required
- The XFitView auto-fit view extension may not work correctly in some scenarios

</details>

---

## 🎉 v2.0.0

> [!IMPORTANT]
> 全新推出 XDataHub - 文本 & 图片 & 视频 & 音频 & Lora 数据中心
> - 可能是目前（相对）最好的数据文件选择加载方案

<details>

### 1. ⭐ 新增 `XDataHub` 数据中心
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- ComfyUI 网页界面顶部栏的执行按钮左侧，粉红色无限图标♾️按钮 点击即可打开 XDataHub 窗口
- 5 种数据可预览，以及支持发送到配套的专属节点中
    - 图片
        - `XImageGet`
    - 视频
        - `XVideoGet`
    - 音频
        - `XAudioGet`
    - Lora
        - `XLoraGet`
    - 文本
        - `XStringGet`
- 媒体文件在列表中加载显示和预览完全基于浏览器原生支持且不使用缓存缩略图
    - 这个方案的坏处是：浏览器原生对媒体文件的加载和预览存在的问题 XDataHub 也会有
        - 问题包括但不限于：
            - 大尺寸图片加载卡顿
            - 视频加载卡顿 或 首帧缩略图加载不出来
            - 某些媒体的 文件格式 或 编码格式 不支持
    - 好处是：不需要安装额外依赖和独立维护，以及不会生成缓存缩略图占用硬盘空间
- 3 种数据发送给节点的方式
    - 拖拽数据卡片（推荐）
    - 选择发送
        - 发送栏中提供列表显示当前工作流中存在的对应专属节点
        - 显示对应的 节点标题名称
        - 使用节点 ID 和颜色作为唯一性区分
- 5 种数据对应的标签页
    - 图片
    - 视频
    - 音频
    - Lora
    - 历史
    - 收藏
- 可通过以下节点配合使用将文本保存到数据库中，并在 XDataHub 的 历史 标签页中查看
    - `XSeed`
        - `xdata_seed`
    - `XAnyToString`
        - `xdata_string`
    - `XDataSave`
        - `xdata_input`
    - 历史 标签页卡片右上角有收藏按钮
- 图片 & 视频 & 音频 数据从以下 ComfyUI 文件夹中读取
    - `input` 文件夹
    - `output` 文件夹
    - 自定义文件夹（XDataHub 设置）
    - 不支持的格式或编码的文件会在卡片显示提示
- Lora 数据从以下 ComfyUI 文件夹中读取
    - `loras` 文件夹（`models\loras`）
- 图片 & 视频 & 音频 支持预览
- Lora 支持编辑信息
    - 模型强度 和 Clip 强度
    - 备注
    - 触发词
        - 支持从 Lora 文件同目录中已存在的 `metadata.json`（ComfyUI-Lora-Manager）导入触发词
- XDataHub 配置文件（.json）和 数据库文件（.db）本地持久化保存
    - 位于 `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`
- 在 XDataHub 控制面板 中提供一些功能设置
    - 支持 浅色 和 深色 主题配色
    - 启动时显示 XDataHub
    - 窗口显示切换快捷键
        - 默认：`Alt + X`
    - XDataHub 默认打开布局
        - 默认
            - 视图居中位置，窗口大小为视图界面的 75%（不会小于 XDataHub 窗口最小尺寸）
        - 左靠边（推荐）
            - 最小窗口宽度在视图界面左侧贴边
        - 右靠边
            - 最小窗口宽度在视图界面右侧贴边
        - 最大化
    - XDataHub 关闭按钮行为
        - 隐藏（推荐）
            - 仅隐藏窗口显示，窗口状态会保持，但会持续占用系统资源，重新打开速度快
        - 销毁
            - 完全关闭 XDataHub，窗口状态不会保持，关闭后不再占用系统资源，重新打开稍慢
    - 贴边隐藏（滑出）
    - 工作中时禁止操作界面
    - 视频和音频的播放相关设置
    - Lora 数据库文件保存到 `models/loras`
        - 启用后，Lora 的数据库文件 `loras_data.db` 将不再保存于 `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`
        - 启用时，现有的 Lora 数据库文件会自动移动到 `models/loras`
            - 如果已存在相同文件会询问
    - 自定义媒体文件夹（路径）
- 在 ComfyUI 设置面板 中提供一些功能设置
    - 将 ♾️ XDataHub 置于 ComfyUI 界面组件之下
        - 会被 ComfyUI 网页界面组件遮盖，请谨慎开启
    - 启用 ♾️ XDataHub（按钮）
- 界面本地化
    - 基于 ComfyUI 界面选择的语言
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化
- 自动和轮询检测工作流是否正在执行以进入文件仅读取模式
    - 使用 ComfyUI 官方 API

### 2. ⭐ 新增 `XDataSave` 文本数据（历史记录）保存节点
`♾️ Xz3r0/XDataHub`
- 接收独特 `xdata_*` 字符串类型数据
    - `xdata_seed`
    - `xdata_string`
- 保存类型（数据库文件名称）
    - `Custom`（默认，自定义名称.db）
    - `Seed`（预设名称：seed_data.db）
    - `String`（预设名称：string_data.db）
- 可选 自定义文件名（有长度限制）
    - 在保存类型为 Custom 时启用
    - 默认为空，如果默认选择了 Custom 未填写自定义文件名会报错
- 可选 额外头部信息（有长度限制）
    - 可自定义输入任意信息作为额外信息一同保存
    - 推荐将 提示词 链接 xdata_input 输入端口，然后将 种子值 转为字符串链接 额外头部信息
- 启用保存 开关按钮
    - 关闭时不会工作
- 数据库文件保存到 `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`
- 文本保存到数据库文件中上限为 `500` 条历史记录
    - 超过 500 条后会开始覆盖最早的历史条目

### 3. ⭐ 新增 `XSeed` 种子值生成节点
`♾️ Xz3r0/Workflow-Processing`
- `xdata_seed` 输出端口
    - 可链接 XDataSave 节点的 xdata_input 输入端口将种子值以字符串进行传递
- 数值位数上限截断
    - 默认 20 位数值
- 不足位数上限时使用 0 补全
    - 一般情况用不上

### 4. 🛠️ 增强 `XAnyToString`
`♾️ Xz3r0/Workflow-Processing`
- 新增 `xdata_string` 输出端口
    - 可链接 XDataSave 节点的 xdata_input 输入端口将转换后的字符串内容进行传递

### 5. ⭐ 新增 `XStringGet` 与 XDataHub 配套的 文本数据接收节点
`♾️ Xz3r0/XDataHub`
- 主要内容 和 头部信息 字符串输出端口
- 支持 XDataHub 的 2 种数据发送方式接收文本数据
- 可显示 主要内容文本 和 额外头部信息
- 使用节点 ID 和颜色作为唯一性区分
- 清空已接收数据按钮
- 前端组件的中英文本地化显示基于 ComfyUI 的界面语言选择
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

### 6. ⭐ 新增 `XImageGet` 与 XDataHub 配套的 图片数据接收节点
`♾️ Xz3r0/XDataHub`
- 图像 和 遮罩 输出端口
- 支持 XDataHub 的 2 种数据发送方式接收图片数据
- 可显示 图片内容 和 文件名
- 编辑遮罩 功能按钮
    - 使用专用 XMaskEditor 遮罩编辑工具
    - 遮罩文件保存在 `input\clipspace` 与官方一致
- 输出占位黑图的开关按钮
    - 开启后，没有图片数据时使用 1x1 像素黑色图片作为输出
- 使用节点 ID 和颜色作为唯一性区分
- 清空已接收数据按钮
- 前端组件的中英文本地化显示基于 ComfyUI 的界面语言选择
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

### 7. ⭐ 新增 `XVideoGet` 与 XDataHub 配套的 视频数据接收节点
`♾️ Xz3r0/XDataHub`
- 视频 输出端口
- 支持 XDataHub 的 2 种数据发送方式接收视频数据
- 可显示 视频内容 和 文件名
- 使用节点 ID 和颜色作为唯一性区分
- 清空已接收数据按钮
- 前端组件的中英文本地化显示基于 ComfyUI 的界面语言选择
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

### 8. ⭐ 新增 `XAudioGet` 与 XDataHub 配套的 音频数据接收节点
`♾️ Xz3r0/XDataHub`
- 音频 输出端口
- 支持 XDataHub 的 2 种数据发送方式接收音频数据
- 可显示 音频内容 和 文件名
- 使用节点 ID 和颜色作为唯一性区分
- 清空已接收数据按钮
- 前端组件的中英文本地化显示基于 ComfyUI 的界面语言选择
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

### 9. ⭐ 新增 `XLoraGet` 与 XDataHub 配套的 Lora 数据接收和加载节点
`♾️ Xz3r0/XDataHub`
- 模型 输入输出端口
- Clip 输入输出端口（可选）
    - 未链接 Clip 时设置的强度值无效
- Lora 触发词 字符串输出端口
- Lora 加载信息 字符串输出端口
    - 显示实际加载的 Lora 以及强度值
- 支持 XDataHub 的 2 种数据发送方式接收 Lora 数据
- 单独调整 Clip 强度 开关
    - 勾选时在列表框中显示 Clip 强度输入框
    - 不勾选时 Clip 强度与 模型强度 保持一致
- Lora 加载列表框
    - 支持拖拽排序
    - 加载顺序为从上至下
    - 首/尾 位置锁定 按钮
    - Lora 开关
        - 关闭后，仅在列表中显示而不会实际使用
    - Lora 文件名鼠标悬停浮动窗
        - 显示 Lora 缩略图
        - 显示 Lora 文件名
        - 显示 Lora 备注
            - 加载自 XDataHub 的 编辑 Lora 信息 窗口中保存的 Lora 备注
    - 模型强度（M）值输入框
        - 数值默认加载自 XDataHub 的 编辑 Lora 信息 窗口中保存的 模型 强度数值
    - Clip 强度（C）值输入框，默认隐藏
        - 数值默认加载自 XDataHub 的 编辑 Lora 信息 窗口中保存的 CLIP 强度数值
    - 触发词
        - 某些 Lora 需要用于激活效果的特定提示词
        - 触发词默认加载自 XDataHub 的 编辑 Lora 信息 窗口中保存的 触发词
        - 刷新按钮
            - 点击刷新按钮时，重新从 XDataHub 获取触发词和备注
        - 支持鼠标左键点击触发词从而 启用或禁用 该提示词
        - 多触发词显示栏 按钮
            - 当 Lora 触发词数量多于 3 个时，在触发词左侧会出现 +数字 的按钮
            - 显示栏可显示全部触发词
            - 可搜索触发词
            - 全开，全关
        - 当有多个触发词输出时，会在字符串中自动使用 `, `（逗号 + 空格）进行分隔
- 前端组件的中英文本地化显示基于 ComfyUI 的界面语言选择
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

### 10. ⭐ 新增 `XMemoryCleanup` 内存显存资源占用清理节点
`♾️ Xz3r0/Workflow-Processing`
- 3 种由 Python 提供的资源占用清理选项 (开关按钮控制)
    - `cleanup_memory` 清理内存
    - `cleanup_node_usage` 清理节点占用（通常为最多占用）
    - `cleanup_vram` 清理显存
- 数据透传 (可选) 输入与输出端口
- 可独立执行
- 由于使用较安全的清理方式，在工作流中使用时可能无法完全清理占用

### 11. ⭐ 新增 `XStringWrap` 自动带分隔的单字符串节点
`♾️ Xz3r0/Workflow-Processing`
- 自动应用分隔
    - 当文本输入框有内容 (或输入) 时，分隔会自动应用，反之如果没有内容时分隔也不会应用
- 提供分隔生效模式
    - `both` 都生效
    - `prefix-only` 仅前分隔
    - `suffix-only` 仅后分隔
- 基于 `XStringGroup` 的分隔方式
    - 提供前/后 2 个分隔
- 独立的节点控制输出开关
    - 关闭后节点不输出任何数据
- 适合在工作流中接收上游的 Lora 触发词作为输出

### 12. ⭐ 新增 `XAnyGate10` 10 路任意类型门控节点
`♾️ Xz3r0/Workflow-Processing`
- 10 路任意类型数据的 输入/输出 端口
    - `input_1 ~ 10` 输入
    - `output_1 ~ 10` 输出
- 每一路都有独立开关按钮，可单独控制是否输出，关闭时输出为空 (`None`)
    - `enable_1 ~ 10`
- 递归输出 端口和对应开关按钮（默认开启）
    - `recursive_output` 递归输出
    - 开启时按 `recursive_order` 递归顺序 返回第一个有效输出
    - 若全部端口无有效输出，则递归输出为空值 (`None`)
- 可自定义的 `recursive_order` 递归顺序
    - 使用 `-` 符号分隔的数字递归顺序列表，支持跳号和插队（例如：跳号 `1-3-5-7-9`，或插队 `5-9-3-7-1`）
        - 仅允许 `1 ~ 10` 数字，且不允许重复
- 此节点适合多路候选数据的优先级透传与分流控制
    - 减少使用麻烦的 ComfyUI 原生 `bypass` `unbypass` 绕过/不绕过 节点功能
    - 比如控制参考图是否输出到 `XKleinRefConditioning` 节点，或控制多个不同提示词按递归顺序输出

### 13. 🪛 调整 所有含有开关按钮的节点
- 统一开关按钮的值名称为 `Enabled` 开启 和 `Disabled` 关闭
    - 原来的 `true` 和 `false` 过于编程语言化

### 14. 🪛 调整 `XAnyToString` `XMath` `XWorkflowSave` 节点
- 调整输入端口的代码内部类型以提高兼容性，降低未来链接下游节点出错的可能性

### 15. 🛠️ 增强 `XResolution` 分辨率设置节点
`♾️ Xz3r0/Workflow-Processing`
- 新增 `image_or_mask` 图像或遮罩 (可选) 输入端口
- 基于输入 图像或遮罩 的分辨率来处理
- 图像或遮罩 的分辨率优先级高于 预设 和 `Custom` 自定义 分辨率

### 16. 🛠️ 增强 `XImageSave` 图像保存节点
`♾️ Xz3r0/File-Processing`
- 新增支持 `mask` 遮罩保存
- 新增 `enable_preview` 启用预览 开关按钮
    - 按钮开启时能预览图片
    - 默认为 `Enabled` 开启

### 17. 🛠️ 增强和修改 `XImageResize` 图像缩放节点
`♾️ Xz3r0/File-Processing`
- 新增 `resize_setting_in` 和 `resize_setting_out` 将所有缩放设置参数进行传递的 (可选) 输入/输出 端口
    - 可以将传递链中首个 `XImageResize` 的所有缩放设置参数继续向后传递至下游 `XImageResize` 节点
        - 在对于需要同时缩放多个不同图片且需要缩放参数相同时能让工作流保持快捷和简洁
- 新增 `use_passed_settings` 使用上游传递的缩放设置参数 开关按钮
    - 按钮关闭时不使用上游传递的缩放设置参数，继续使用自身设置参数
    - 默认为 `Enabled` 开启
- 新增 `output_resize_settings` 缩放设置参数输出传递 控制按钮
    - 按钮关闭时不再继续向下游的 `XImageResize` 节点传递缩放设置参数 (等同于断开输出端口链接，输出为空值 `None`)
    - 默认为 `Enabled` 开启
- 修改 `target_edge` 目标边长 数值的步进为 `1`
    - 现在可以精确设置目标边长的数值了

### 18. 🩹 修复 `XFitView` `XFloatingWindow` 网页扩展
- 修复扩展在 ComfyUI 页面设置 的对应设置选项没有正确显示 中/英 本地化的问题

### 19. 🩹 修复或新增或功能的改变
- 如果您发现有些变化没有在上方的更新内容中提及，那肯定是我想不起来了🤣
- 但我能确定的是又新增了一些我还未发现的 BUG🫠

### 20. 📜 项目仓库开源协议更换为 GPL-3.0
- 对普通使用者无影响

### 未来计划
- XDataHub 界面改为 Vercel 风格
- 可选的缓存缩略图功能
    - 对于需要界面流畅度且可接受缓存缩略图文件占用硬盘空间的用户

### 部分已知问题
- 更改 ComfyUI 界面语言时，XDataHub 和配套节点界面没有实时切换
    - 现在需要刷新一次网页
- 更改 XDataHub 主题（浅色和深色）窗口标题栏没有正常改变
    - 现在需要刷新一次网页

> [!NOTE]
> 如果在任何一次更新中我修改（调整）了节点的输入/输出端口和设置参数导致您的工作流需要修复（重新加载）这些节点，我很抱歉🥺
> - 通常来说做出这些修改（调整）可能是因为节点功能改变（新增或删减），亦或者是原先使用的名称信息在后续我重新审查后认为不够直观或不符合规范
> - 虽然新增功能也可能会导致节点界面改变而需要对节点进行修复（重新加载），但是节点的新增功能更新基本属于正面反馈，比单纯的修改更容易让人接受一些
> - 我也有自己长期稳定使用的工作流，所以我了解更新节点后需要消耗额外时间对工作流的老版本节点进行修复会让人不好受
>    - 我尽量在版本更新时让新增功能多于修改，希望更多的正面反馈能够抵消一些负面反馈😇

---

> [!IMPORTANT]
> Introducing XDataHub - Text & Image & Video & Audio & Lora Data Center
> - Possibly the best (relatively) data file selection and loading solution currently available

### 1. ⭐ Added `XDataHub` Data Center
`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`
- Pink infinity icon ♾️ button on the left side of the execute button in the top bar of the ComfyUI web interface. Click to open the XDataHub window.
- 5 types of data can be previewed and sent to matching dedicated nodes:
    - Images
        - `XImageGet`
    - Videos
        - `XVideoGet`
    - Audio
        - `XAudioGet`
    - Lora
        - `XLoraGet`
    - Text
        - `XStringGet`
- Media file loading and previewing in the list is entirely based on native browser support without using cached thumbnails.
    - The downside of this approach: XDataHub inherits all the issues that native browser media loading and previewing has.
        - Issues include but are not limited to:
            - Large image loading lag
            - Video loading lag or first frame thumbnail fails to load
            - Unsupported file formats or encoding formats for certain media
    - The benefits: No need to install extra dependencies or maintain independently, and no cached thumbnails occupying disk space.
- 3 ways to send data to nodes:
    - Drag data cards (Recommended)
    - Select to send
        - The send bar provides a list showing corresponding dedicated nodes existing in the current workflow.
        - Displays the node title name.
        - Uses node ID and color for unique identification.
- Tabs for 5 types of data:
    - Images
    - Videos
    - Audio
    - Lora
    - History
    - Favorites
- Text can be saved to the database and viewed in XDataHub's History tab using the following nodes:
    - `XSeed`
        - `xdata_seed`
    - `XAnyToString`
        - `xdata_string`
    - `XDataSave`
        - `xdata_input`
    - Cards in the History tab have a favorite button in the top-right corner.
- Image & Video & Audio data are read from the following ComfyUI folders:
    - `input` folder
    - `output` folder
    - Custom folders (XDataHub settings)
    - Files with unsupported formats or encodings will show a prompt on the card.
- Lora data is read from the following ComfyUI folder:
    - `loras` folder (`models\loras`)
- Images & Videos & Audio support preview.
- Lora supports editing information:
    - Model strength and Clip strength
    - Notes
    - Trigger words
        - Supports importing trigger words from existing `metadata.json` (ComfyUI-Lora-Manager) in the same directory as the Lora file.
- XDataHub configuration files (.json) and database files (.db) are persisted locally.
    - Located at `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`
- XDataHub Control Panel provides some functional settings:
    - Supports Light and Dark theme colors
    - Show XDataHub on startup
    - Window toggle shortcut
        - Default: `Alt + X`
    - XDataHub default open layout:
        - Default
            - Centered position, window size is 75% of the viewport (not smaller than XDataHub's minimum window size)
        - Left Edge (Recommended)
            - Minimum window width aligned to the left edge of the viewport
        - Right Edge
            - Minimum window width aligned to the right edge of the viewport
        - Maximized
    - XDataHub close button behavior:
        - Hide (Recommended)
            - Only hides the window display; window state is preserved, but it continues to occupy system resources. Reopening is fast.
        - Destroy
            - Completely closes XDataHub; window state is not preserved. Does not occupy system resources after closing. Reopening is slightly slower.
    - Edge Hide (Slide Out)
    - Disable UI interaction while working
    - Video and audio playback related settings
    - Save Lora database file to `models/loras`
        - When enabled, the Lora database file `loras_data.db` will no longer be saved to `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`
        - When enabled, existing Lora database files will automatically move to `models/loras`
            - If a file already exists, it will prompt.
    - Custom media folders (paths)
- ComfyUI Settings Panel provides some functional settings:
    - Place ♾️ XDataHub beneath ComfyUI interface components
        - Will be covered by ComfyUI web interface components; enable with caution.
    - Enable ♾️ XDataHub (button)
- Interface localization:
    - Based on the language selected in the ComfyUI interface
    - Provides Chinese and English localization
        - Simplified Chinese and Traditional Chinese display as Chinese localization
        - Other languages display as English localization
- Automatically and periodically polls to detect if the workflow is executing to enter file read-only mode.
    - Uses ComfyUI official API

### 2. ⭐ Added `XDataSave` Text Data (History Record) Save Node
`♾️ Xz3r0/XDataHub`
- Receives unique `xdata_*` string type data:
    - `xdata_seed`
    - `xdata_string`
- Save type (database file name):
    - `Custom` (default, custom name.db)
    - `Seed` (preset name: seed_data.db)
    - `String` (preset name: string_data.db)
- Optional custom file name (with length limit):
    - Enabled when save type is Custom
    - Default is empty; if Custom is selected without filling in a custom file name, it will error.
- Optional extra header information (with length limit):
    - Can input any custom information as additional information to save together.
    - Recommended to link Prompt to xdata_input input port, then convert Seed value to string and link to Extra Header Information.
- Enable Save toggle button:
    - When disabled, it will not work.
- Database files are saved to `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`.
- Text saved to database file has an upper limit of `500` history records.
    - After exceeding 500 records, it will start overwriting the earliest history entries.

### 3. ⭐ Added `XSeed` Seed Value Generation Node
`♾️ Xz3r0/Workflow-Processing`
- `xdata_seed` output port:
    - Can link to XDataSave node's xdata_input input port to pass the seed value as a string.
- Numeric digit upper limit truncation:
    - Default 20 digits
- Pads with zeros when below the upper limit.
    - Generally not needed in most cases.

### 4. 🛠️ Enhanced `XAnyToString`
`♾️ Xz3r0/Workflow-Processing`
- Added `xdata_string` output port:
    - Can link to XDataSave node's xdata_input input port to pass the converted string content.

### 5. ⭐ Added `XStringGet` Text Data Receive Node (Companion with XDataHub)
`♾️ Xz3r0/XDataHub`
- Main content and header information string output ports.
- Supports XDataHub's 2 data sending methods to receive text data.
- Can display main content text and extra header information.
- Uses node ID and color for unique identification.
- Clear received data button.
- Frontend component Chinese/English localization display based on ComfyUI interface language selection.
    - Provides Chinese and English localization.
        - Simplified Chinese and Traditional Chinese display as Chinese localization.
        - Other languages display as English localization.

### 6. ⭐ Added `XImageGet` Image Data Receive Node (Companion with XDataHub)
`♾️ Xz3r0/XDataHub`
- Image and Mask output ports.
- Supports XDataHub's 2 data sending methods to receive image data.
- Can display image content and file name.
- Edit Mask function button:
    - Uses dedicated XMaskEditor mask editing tool.
    - Mask files are saved to `input\clipspace`, consistent with the official approach.
- Output placeholder black image toggle button:
    - When enabled, uses a 1x1 pixel black image as output when no image data is available.
- Uses node ID and color for unique identification.
- Clear received data button.
- Frontend component Chinese/English localization display based on ComfyUI interface language selection.
    - Provides Chinese and English localization.
        - Simplified Chinese and Traditional Chinese display as Chinese localization.
        - Other languages display as English localization.

### 7. ⭐ Added `XVideoGet` Video Data Receive Node (Companion with XDataHub)
`♾️ Xz3r0/XDataHub`
- Video output port.
- Supports XDataHub's 2 data sending methods to receive video data.
- Can display video content and file name.
- Uses node ID and color for unique identification.
- Clear received data button.
- Frontend component Chinese/English localization display based on ComfyUI interface language selection.
    - Provides Chinese and English localization.
        - Simplified Chinese and Traditional Chinese display as Chinese localization.
        - Other languages display as English localization.

### 8. ⭐ Added `XAudioGet` Audio Data Receive Node (Companion with XDataHub)
`♾️ Xz3r0/XDataHub`
- Audio output port.
- Supports XDataHub's 2 data sending methods to receive audio data.
- Can display audio content and file name.
- Uses node ID and color for unique identification.
- Clear received data button.
- Frontend component Chinese/English localization display based on ComfyUI interface language selection.
    - Provides Chinese and English localization.
        - Simplified Chinese and Traditional Chinese display as Chinese localization.
        - Other languages display as English localization.

### 9. ⭐ Added `XLoraGet` Lora Data Receive and Load Node (Companion with XDataHub)
`♾️ Xz3r0/XDataHub`
- Model input/output ports.
- Clip input/output ports (optional):
    - Strength value set without linking Clip is invalid.
- Lora trigger words string output port.
- Lora load information string output port:
    - Displays the actually loaded Lora and strength values.
- Supports XDataHub's 2 data sending methods to receive Lora data.
- Separate Clip strength adjustment toggle:
    - When checked, displays Clip strength input box in the list.
    - When unchecked, Clip strength remains consistent with Model strength.
- Lora load list box:
    - Supports drag-and-drop sorting.
    - Load order is from top to bottom.
    - First/Last position lock buttons.
    - Lora toggle:
        - When disabled, only displays in the list without actually using it.
    - Lora file name mouse hover floating window:
        - Displays Lora thumbnail.
        - Displays Lora file name.
        - Displays Lora notes.
            - Loaded from Lora notes saved in XDataHub's Edit Lora Information window.
    - Model strength (M) value input box:
        - Values default to loading from Model strength values saved in XDataHub's Edit Lora Information window.
    - Clip strength (C) value input box, hidden by default:
        - Values default to loading from CLIP strength values saved in XDataHub's Edit Lora Information window.
    - Trigger words:
        - Certain Loras require specific prompt words to activate effects.
        - Trigger words default to loading from trigger words saved in XDataHub's Edit Lora Information window.
        - Refresh button:
            - Clicking the refresh button re-fetches trigger words and notes from XDataHub.
        - Supports left-clicking trigger words to enable or disable the prompt.
        - Multiple trigger words display bar button:
            - When Lora trigger words exceed 3, a +number button appears on the left side of the trigger words.
            - Display bar can show all trigger words.
            - Can search trigger words.
            - Enable All, Disable All.
        - When multiple trigger words are output, `, ` (comma + space) is automatically used as separator in the string.
- Frontend component Chinese/English localization display based on ComfyUI interface language selection.
    - Provides Chinese and English localization.
        - Simplified Chinese and Traditional Chinese display as Chinese localization.
        - Other languages display as English localization.

### 10. ⭐ Added `XMemoryCleanup` Memory and VRAM Resource Cleanup Node
`♾️ Xz3r0/Workflow-Processing`
- 3 resource cleanup options provided by Python (controlled by toggle buttons):
    - `cleanup_memory`: Cleanup memory
    - `cleanup_node_usage`: Cleanup node usage (usually the most resource-intensive)
    - `cleanup_vram`: Cleanup VRAM
- Data passthrough (optional) input and output ports.
- Can execute independently.
- Due to using a safer cleanup method, it may not fully cleanup usage when used in workflows.

### 11. ⭐ Added `XStringWrap` Auto-Separated Single String Node
`♾️ Xz3r0/Workflow-Processing`
- Auto-apply separator:
    - When the text input box has content (or input), the separator is automatically applied; conversely, if there is no content, the separator is not applied.
- Provides separator effect mode:
    - `both`: Both enabled
    - `prefix-only`: Prefix only
    - `suffix-only`: Suffix only
- Based on `XStringGroup`'s separator method:
    - Provides prefix/suffix 2 separators.
- Independent node control output toggle:
    - When disabled, the node outputs no data.
- Suitable for receiving upstream Lora trigger words as output in workflows.

### 12. ⭐ Added `XAnyGate10` 10-Way Any Type Gate Node
`♾️ Xz3r0/Workflow-Processing`
- 10-way any type data input/output ports:
    - `input_1 ~ 10`: Input
    - `output_1 ~ 10`: Output
- Each way has an independent toggle button to control whether to output; when disabled, outputs empty (`None`):
    - `enable_1 ~ 10`
- Recursive output port and corresponding toggle button (default enabled):
    - `recursive_output`: Recursive output
    - When enabled, returns the first valid output according to `recursive_order` recursive sequence.
    - If all ports have no valid output, recursive output is empty value (`None`).
- Customizable `recursive_order` recursive sequence:
    - Uses numeric recursive sequence list separated by `-` symbol, supports skipping numbers and interleaving (e.g., skip `1-3-5-7-9`, or interleave `5-9-3-7-1`).
        - Only allows `1 ~ 10` numbers, and duplicates are not allowed.
- This node is suitable for priority passthrough and distribution control of multi-way candidate data:
    - Reduces the use of troublesome ComfyUI native `bypass` `unbypass` node functionality.
    - For example, controlling whether reference images output to `XKleinRefConditioning` node, or controlling multiple different prompts to output in recursive order.

### 13. 🪛 Adjusted All Nodes with Toggle Buttons
- Unified toggle button value names to `Enabled` and `Disabled`.
    - The original `true` and `false` were too programming-language-oriented.

### 14. 🪛 Adjusted `XAnyToString` `XMath` `XWorkflowSave` Nodes
- Adjusted internal code types of input ports to improve compatibility and reduce the possibility of errors when linking downstream nodes in the future.

### 15. 🛠️ Enhanced `XResolution` Resolution Setting Node
`♾️ Xz3r0/Workflow-Processing`
- Added `image_or_mask` image or mask (optional) input port.
- Processes based on the resolution of the input image or mask.
- Image or mask resolution has higher priority than Preset and `Custom` custom resolution.

### 16. 🛠️ Enhanced `XImageSave` Image Save Node
`♾️ Xz3r0/File-Processing`
- Added support for `mask` mask saving.
- Added `enable_preview` Enable Preview toggle button:
    - When enabled, can preview images.
    - Default is `Enabled`.

### 17. 🛠️ Enhanced and Modified `XImageResize` Image Resize Node
`♾️ Xz3r0/File-Processing`
- Added `resize_setting_in` and `resize_setting_out` (optional) input/output ports to pass all resize setting parameters:
    - Can pass all resize setting parameters from the first `XImageResize` in the chain to downstream `XImageResize` nodes.
        - Makes workflows concise when scaling multiple different images simultaneously with the same resize parameters.
- Added `use_passed_settings` Use Upstream Passed Resize Setting Parameters toggle button:
    - When disabled, does not use upstream passed resize setting parameters; continues to use its own setting parameters.
    - Default is `Enabled`.
- Added `output_resize_settings` Output Resize Setting Parameters Pass-through control button:
    - When disabled, no longer continues to pass resize setting parameters to downstream `XImageResize` nodes (equivalent to disconnecting output port link; output is empty value `None`).
    - Default is `Enabled`.
- Modified `target_edge` target edge numeric step to `1`.
    - Now can precisely set target edge values.

### 18. 🩹 Fixed `XFitView` `XFloatingWindow` Web Extensions
- Fixed the issue where corresponding settings options in ComfyUI Page Settings did not correctly display Chinese/English localization.

### 19. 🩹 Fixed or Added or Changed Functionality
- If you find some changes not mentioned in the update content above, I definitely can't recall them 🤣.
- But I can confirm that some new BUGs I haven't discovered yet have been added 🫠.

### 20. 📜 Project Repository Open Source License Changed to GPL-3.0
- No impact on ordinary users.

### Future Plans
- Change XDataHub interface to Vercel style.
- Optional cached thumbnail functionality:
    - For users who need interface fluidity and can accept cached thumbnail files occupying disk space.

### Known Issues
- When changing ComfyUI interface language, XDataHub and matching node interfaces do not switch in real-time.
    - Now requires refreshing the web page once.
- When changing XDataHub theme (light and dark), the window title bar does not change properly.
    - Now requires refreshing the web page once.

> [!NOTE]
> If in any update I modify (adjust) node input/output ports and setting parameters causing your workflow to need to fix (reload) these nodes, I apologize 🥺.
> - Usually, making these modifications (adjustments) may be due to node functionality changes (additions or removals), or the originally used name information was deemed not intuitive or non-compliant after my later review.
> - Although adding functionality may also cause node interface changes requiring node fixes (reloads), node feature updates are generally positive feedback and easier to accept than simple modifications.
> - I also have my own long-term stable workflow, so I understand that updating nodes requires extra time to fix old version nodes in the workflow, which can be uncomfortable.
>    - I try to make new features outweigh modifications during version updates, hoping more positive feedback can offset some negative feedback 😇.

</details>

---

## 🎉 v1.7.0
<details>

### 1. ⭐ 新增 `XKleinRefConditioning` FLUX.2-klein 参考条件自动处理节点
`♾️ Xz3r0/Workflow-Processing`
- FLUX.2-klein 工作流的参考条件链路节点，用来把多张参考图自动编码并同时追加到
正面条件与负面条件两条链路。
    - 适合需要在 文生图/单图编辑/多图编辑 模式来回切换的工作流场景
- 支持 4 张可选参考图
- 没有输入参考图时正面和负面条件会直接透传，即文生图模式

### 2. 🛠️ 增强 `XImageResize` 图像缩放节点
- 新增缩放条件选择
    - `Always` 总是缩放 (默认)
    - `Only if Larger` 仅当图像大于目标时缩放
    - `Only if Smaller` 仅当图像小于目标时缩放
- 缩放条件仅作用于 `Long` / `Short` / `Megapixels` 长边/短边/百万像素 模式
    - 当条件不满足时，会跳过缩放，但整除与偏移仍会继续执行

### 3. 🪛 调整 节点注册 (加载)
- 移除原先在 ComfyUI 启动时控制台的相关输出信息
- 现在只有额外依赖 (比如 FFmpeg) 在用户的电脑 (系统环境 PATH) 中检测不到时才会在 ComfyUI 控制台中提示

---

### 1. ⭐ Added `XKleinRefConditioning` FLUX.2-klein Reference Conditioning Auto-Processing Node
`♾️ Xz3r0/Workflow-Processing`
- A reference-conditioning chain node for FLUX.2-klein workflows, used to
  automatically encode multiple reference images and append them to both
  positive and negative conditioning chains at the same time.
    - Suitable for workflow scenarios that need to switch between text-to-image,
      single-image editing, and multi-image editing modes.
- Supports up to 4 optional reference images.
- If no reference image is provided, positive and negative conditioning are
  passed through directly (text-to-image mode).

### 2. 🛠️ Enhanced `XImageResize` Image Resize Node
- Added resize-condition options:
    - `Always`: Always resize (default)
    - `Only if Larger`: Resize only when the image is larger than the target
    - `Only if Smaller`: Resize only when the image is smaller than the target
- Resize conditions apply only to `Long` / `Short` / `Megapixels` modes.
    - When the condition is not met, resizing is skipped, but divisibility
      adjustment and offset are still applied.

### 3. 🪛 Adjusted Node Registration (Loading)
- Removed the related console output messages that previously appeared when
  ComfyUI starts.
- Now, messages are shown in the ComfyUI console only when extra dependencies
  (such as FFmpeg) are not detected on the user's system PATH.
</details>

---

## 🎉 v1.6.0
<details>

### ⚠️ 注意
- 本次 `1.6.0` 版本更新为本项目至今改动最多的更新，有些改动我可能记不起来加到更新日志中了
- 如果发现问题请进入 Github 主页的 Issues 提交反馈


### 1. ⭐ 新增 `XAnyToString` 任意数据转换为字符串节点
- 任意数据的输入与透传输出端口 和 转换为字符串的输出端口
- 我知道大多数人都在使用的那些知名自定义节点库几乎都有这个功能的节点，但是我的节点库没有，所以我就是要重新造轮子!😈
- `XMath` 节点的 输入 A/B 端口可以接收整数和浮点数并输出为整数和浮点数，加上这个新节点现在 整数/浮点数/字符串 这 3 个主要数据类型都有节点可以转换了😌

### 2. ⭐ 新增 `XMarkdownSave` Markdown 文件保存节点
- 将字符串内容保存为 Markdown 格式文件
- 头部\主要\尾部 字符串文本输入框
- 可以优先使用的可选 头部\主要\尾部 字符串输入端口
- 头部\主要\尾部 内容之间的分隔方式 (默认为：`none` 无换行):
    - `none` 无分隔，内容直接相连
    - `newline` 换行 (\n)
- 使用 `newline` 换行分隔时的换行次数 (默认为：`1` 换行 1 次)
- 字符串内容和文件保存路径的输出端口
- 支持日期标识符的文件名和子文件夹名

### 3. 🪛 调整 `XImageResize` 图像缩放节点
- 移除 长/短边 模式的百万像素限制保护功能
    - 经过再次思考，我认为这个限制保护功能在节点已经有了 `Megapixels` 百万像素缩放模式的情况下有些多余
- 将百万像素输入值范围改为 `0.1-100` (默认为：1.0)
- 将输出端口的名称改为 `Processed_Images` (处理后的图像)
- 节点遵循官方缩放节点风格，批处理时整批统一目标尺寸缩放

### 4. 🪛 调整 `XWorkflowSave` 工作流元数据 JSON 保存节点
- 移除 `FullWorkflow` 保存模式
    - 经过再次思考，我认为这个模式在节点已经有了数据更加完整的 `Prompt+FullWorkflow` 保存模式的情况下有些多余
- 将 `Standard` 保存模式名称改为 `Native` (原生)
    - 原生模式所保存 JSON 的元数据 (Prompt + Workflow 字段) 与官方的保存图片节点所保存到图片中的元数据一致 (`XImageSave` 和 `XLatentSave` 节点保存的元数据也是一致的)

### 5. 🛠️ 增强 `XAudioSave` 音频保存节点
- 新增 `FLAC` 无损文件保存格式
    - `FLAC` 格式支持工作流元数据嵌入，支持直接拖入 ComfyUI 网页界面读取工作流
        - `WAV` 格式并不支持工作流元数据嵌入，虽然两个音频格式都是无损类，但 `WAV` 格式是精度更高的 32 位浮点 所以音频质量会更高些 (虽然对于绝大多数人来说和 `FLAC` 没区别)
- 新增选择音频格式的下拉菜单:
    - `WAV`
    - `FLAC` (默认)

### 6. 🛠️ 增强 `XVideoSave` 视频保存节点
- 新增 `MP4` 文件保存格式
    - `MP4` 格式支持工作流元数据嵌入，支持直接拖入 ComfyUI 网页界面读取工作流
        - 虽然 `MP4` 支持拖入网页界面读取工作流，但是 `MP4` 格式对无损和音频合并的兼容性没有 `MKV` 格式好
        - 虽然 `MKV` 是无损和音频合并兼容性最佳的格式，但是 ComfyUI 网页界面不支持读取嵌入到 `MKV` 的工作流元数据，所以也无法拖入到 ComfyUI 网页界面加载工作流
- 新增选择音频格式的下拉菜单:
    - `MKV`
    - `MP4` (默认)
        - 如果因为 `MP4` 的兼容性遇到报错可以选择 `MKV` (但是就不支持加载工作流了。无论选什么格式都有问题，头痛😕)

### 7. 🛠️ 增强 `XMetadataWorkflow` 工作流元数据可视化查看网页工具
- 将原先工具内部解析多种不同文件和不同元数据格式的单一实现方式，改为独立分开的元数据解析模式
    - 将元数据解析模式分开独立可以大幅降低以后的维护难度，但也会降低对使用者的易用性，因为不再是原来那样全自动了.
- 新增位于网页工具视图顶部的元数据解析模式选择按钮 (默认为：`Native` 原生模式)
    - `📋 Native` 原生 模式，仅基于元数据中的 Workflow 字段数据进行解析
    - `🔗 Native (Merged)` 原生合并 模式，基于元数据中的 Prompt 和 Workflow 双字段进行合并解析
    - `🔗 P+FW` Prompt 和 Full Workflow 模式，基于元数据中的 Prompt 和 Full Workflow 双字段进行合并解析
        - 这个模式专门用于解析 `XWorkflowSave` 节点保存模式 `Prompt+FullWorkflow` 的 JSON
- 新增 `💾 Convert XWorkflowSave JSON` 转换 JSON 功能，用于转换 `XWorkflowSave` 所保存的 JSON 数据可以被 ComfyUI 网页界面加载的格式
    - 节点保存的 JSON 数据有着嵌套所以无法被 ComfyUI 网页界面直接加载，数据的嵌套是为了可以让网页工具在解析时可以分清楚数据中哪个部分属于 Prompt 字段以及哪个部分属于 (Full)Workflow, 这个转换功能会删除数据中的嵌套
    - 需要注意，使用转换功能删除嵌套后的 JSON 就只能使用 `Native` 原生模式解析了
- 新增 🔄️ 重置网页按钮
    - 按钮位于网页工具视图右上角

### 8. 🛠️ 增强 `XFitView` 网页扩展
- 适应视图支持子图 (Subgraph) 页面
    - ComfyUI 设置页面中已新增工作流和子图分别在 进入/退出 时的适应视图设置选项

### 9. 🛠️ 增强 `XLatentSave` 和 `XLatentLoad` Latnet 处理节点
- 代码内部添加 `Latent` 数据基础验证功能，以验证获取或加载的 Latent 是否符合 ComfyUI 规范
    - Latent 基础验证：
        - 类型验证 - 必须是字典 (dict)
        - 键验证 - 必须包含 "samples" 键
        - 张量验证 - samples 必须是 torch.Tensor
        - 维度验证 - samples 必须是 4D [B,C,H,W] 或 5D [B,C,T,H,W]
    - 兼容：图像、音频、3D、视频、Inpaint、批量处理等所有 ComfyUI 标准 4D 或 5D 的 Latent 类型
- `XLatentSave` 和 `XLatentLoad` 在获取 Latent 并处理时，不会验证 Latent 可能带有的额外可选键是否符合规范，例如:
    - noise_mask
    - batch_index
    - type
- 额外的可选键并不是必须数据，无论是基础数据还是可选数据都是上游生成 Latent 的节点负责的，如果生成的 Latent 不符合规范，这属于是上游节点的问题，并不是 `XLatentSave` 和 `XLatentLoad` 的责任

### 10. 🛠️增强和调整 所有节点和网页扩展
- 所有节点的代码规范迁移至 V3 API
    - 不会影响节点原本的功能，除非迁移的过程中搞错了什么
- 所有节点和网页扩展进行了代码优化和修复 Bug (然后引入新的未知 Bug🤣)

---

### ⚠️ Notes
- This `1.6.0` update is the largest update in this project so far, and I
  may have forgotten to include some changes in this changelog.
- If you find any issues, please submit feedback in GitHub Issues.


### 1. ⭐ Added `XAnyToString` Any Data to String Node
- Includes an input port for any data with passthrough output, plus a
  dedicated string-converted output port.
- I know most major custom node packs already have this kind of node, but my
  pack did not, so I decided to reinvent the wheel 😈
- The `XMath` node's Input A/B ports can accept integers and floats and output
  integers and floats. With this new node, all three main data types
  (int/float/string) now have conversion support 😌

### 2. ⭐ Added `XMarkdownSave` Markdown File Save Node
- Saves string content as a Markdown file.
- Header/Main/Footer string text input boxes.
- Optional Header/Main/Footer string input ports with higher priority.
- Separator mode between Header/Main/Footer content (default: `none`):
    - `none`: No separator, content is directly concatenated.
    - `newline`: New line (`\n`).
- Number of line breaks when using `newline` (default: `1`).
- Output ports for string content and file save path.
- Supports date identifiers in file names and subfolder names.

### 3. 🪛 Adjusted `XImageResize` Image Resize Node
- Removed megapixel protection limit in Long/Short edge modes.
    - After reconsideration, this felt redundant because the node already has
      a dedicated `Megapixels` mode.
- Changed megapixels input range to `0.1-100` (default: 1.0).
- Renamed output port to `Processed_Images`.
- The node now follows the official resize-node behavior:
  in batch mode, the whole batch is resized to one shared target resolution.

### 4. 🪛 Adjusted `XWorkflowSave` Workflow Metadata JSON Save Node
- Removed `FullWorkflow` save mode.
    - After reconsideration, this felt redundant because
      `Prompt+FullWorkflow` already provides more complete data.
- Renamed `Standard` save mode to `Native`.
    - Metadata saved in Native mode (`Prompt` + `Workflow`) is consistent with
      metadata saved into images by ComfyUI official save-image behavior
      (also consistent with metadata saved by `XImageSave` and
      `XLatentSave`).

### 5. 🛠️ Enhanced `XAudioSave` Audio Save Node
- Added `FLAC` lossless save format.
    - `FLAC` supports embedded workflow metadata and can be dragged directly
      into the ComfyUI web UI to load workflows.
        - `WAV` does not support embedded workflow metadata. Although both are
          lossless formats, `WAV` uses higher-precision 32-bit float, so audio
          quality can be slightly higher (though for most users there's no
          practical difference from `FLAC`).
- Added an audio format dropdown:
    - `WAV`
    - `FLAC` (default)

### 6. 🛠️ Enhanced `XVideoSave` Video Save Node
- Added `MP4` save format.
    - `MP4` supports embedded workflow metadata and can be dragged directly
      into the ComfyUI web UI to load workflows.
        - Even though `MP4` supports drag-and-load workflows in the web UI,
          its compatibility for lossless mode and audio merge is not as good
          as `MKV`.
        - `MKV` has better compatibility for lossless mode and audio merge,
          but the ComfyUI web UI cannot read workflow metadata embedded in
          `MKV`, so you cannot drag `MKV` back into the UI to load workflows.
- Added a video format dropdown:
    - `MKV`
    - `MP4` (default)
        - If `MP4` compatibility causes errors, switch to `MKV` (but workflow
          loading from drag-and-drop will not be available).

### 7. 🛠️ Enhanced `XMetadataWorkflow` Workflow Metadata Visualization Web Tool
- Reworked metadata parsing from one mixed parser into separate parser modes
  for different file types and metadata structures.
    - This greatly reduces future maintenance cost, but is less user-friendly
      than the previous fully automatic behavior.
- Added metadata parse-mode buttons at the top of the web tool
  (default: `Native`):
    - `📋 Native`: Parses only the `Workflow` field.
    - `🔗 Native (Merged)`: Merges and parses both `Prompt` and `Workflow`.
    - `🔗 P+FW`: Merges and parses both `Prompt` and `Full Workflow`.
        - This mode is specifically for JSON saved by `XWorkflowSave` with
          `Prompt+FullWorkflow`.
- Added `💾 Convert XWorkflowSave JSON` feature to convert JSON saved by
  `XWorkflowSave` into a format that can be loaded by the ComfyUI web UI.
    - The node-saved JSON uses nested structure, which the ComfyUI web UI
      cannot load directly. Nesting is used so the web tool can distinguish
      which parts belong to `Prompt` and which parts belong to
      `(Full)Workflow`. This conversion removes that nesting.
    - After conversion (nesting removed), the JSON can only be parsed with
      `Native` mode.
- Added a `🔄️ Reset Web` button.
    - Located in the top-right of the web tool view.

### 8. 🛠️ Enhanced `XFitView` Web Extension
- Fit View now supports Subgraph pages.
    - ComfyUI settings now include separate fit-view options for workflow and
      subgraph when entering/leaving.

### 9. 🛠️ Enhanced `XLatentSave` and `XLatentLoad` Latent Processing Nodes
- Added built-in basic `Latent` data validation to verify whether fetched or
  loaded Latent data follows ComfyUI standards:
    - Type validation: must be a dictionary (`dict`)
    - Key validation: must include `"samples"` key
    - Tensor validation: `samples` must be `torch.Tensor`
    - Dimension validation: `samples` must be 4D `[B,C,H,W]` or
      5D `[B,C,T,H,W]`
    - Compatibility: image, audio, 3D, video, inpaint, batch processing, and
      all standard ComfyUI 4D/5D Latent types
- `XLatentSave` and `XLatentLoad` do not validate whether optional extra keys
  in Latent are standard-compliant, such as:
    - `noise_mask`
    - `batch_index`
    - `type`
- Optional extra keys are not required data. Whether base data or optional
  data, responsibility belongs to upstream nodes that generate the Latent.
  If generated Latent is non-compliant, that is an upstream-node issue, not
  the responsibility of `XLatentSave`/`XLatentLoad`.

### 10. 🛠️ Enhanced and Adjusted All Nodes and Web Extensions
- Migrated all node code style to V3 API.
    - Original node functionality should remain unchanged unless something was
      broken during migration.
- Performed code optimization and bug fixes across all nodes and web
  extensions (and probably introduced some new unknown bugs 🤣)
</details>

---

## 🎉 v1.5.0
<details>

### 1. ⭐ 新增 `XImageResize` 图像缩放节点
- 节点将在保持图像原始宽高比不变的情况下，提供 4 种缩放基准模式进行图像缩放 (默认为：`Long` 长边)
    - `edge_mode` (下拉选择): 缩放基准
        - `Long`: 以长边为基准（横屏的宽，竖屏的高）
        - `Short`: 以短边为基准（横屏的高，竖屏的宽）
        - `Megapixels`: 以百万像素为基准（忽略 目标边长 `target_edge`）
        - `Scale Multiplier`: 以缩放倍率为基准（忽略 目标边长 `target_edge`）
- 使用 `Long` 与 `Short` 长边/短边 模式时，可设置百万像素值进行分辨率限制以保持图像不会超过目标百万像素值。如果需要图像完全按照长/短边进行缩放，记得保持设置百万像素目标值 `Megapixels` 为：`0.0`
- 提供与 ComfyUI 官方节点相同的 5 种图像缩放的插值算法
- 图像分辨率的整除限制功能，以支持一些特殊模型对分辨率的整数要求
    - `divisible_mode` (下拉选择): 取整方式（默认：`Disabled`）
        - `Disabled`: 禁用整除调整
        - `Nearest`: 取最接近的倍数
        - `Up`: 向上取整
        - `Down`: 向下取整
- 分辨率偏移功能，可以对最终分辨率的 宽和高 分别进行额外的增减

### 2. 🛠️ 增强 `XResolution` 节点
- 分辨率的整除限制功能，以支持一些特殊模型对分辨率的整数要求
    - `divisible_mode` (下拉选择): 取整方式（默认：`Disabled`）
        - `Disabled`: 禁用整除调整
        - `Nearest`: 取最接近的倍数
        - `Up`: 向上取整
        - `Down`: 向下取整
- 分辨率偏移功能，可以对最终分辨率的 宽和高 分别进行额外的增减


`碎碎念`:
    图像缩放节点其实在最开始新增分辨率节点的时候我就想要一起做了，但是当时不知道什么原因我给忘了，并且这段时间我都没有更新自己的图像相关的工作流，所以直到现在我才想起来😅
    呃...但我感觉还是有其他什么东西我也忘了没做🤔

---

### 1. ⭐ Added `XImageResize` Image Resize Node
- The node provides 4 scaling modes while maintaining the original aspect ratio of the image (default: `Long` long edge)
    - `edge_mode` (dropdown): Scaling reference
        - `Long`: Based on long edge (width for landscape, height for portrait)
        - `Short`: Based on short edge (height for landscape, width for portrait)
        - `Megapixels`: Based on megapixel count (ignores `target_edge`)
        - `Scale Multiplier`: Based on scale multiplier (ignores `target_edge`)
- When using `Long` or `Short` mode, you can set a megapixel value to limit the resolution to prevent the image from exceeding the target megapixel count. If you want the image to scale completely according to the long/short edge, remember to keep the `Megapixels` target value at: `0.0`
- Provides the same 5 image scaling interpolation algorithms as ComfyUI official nodes
- Image resolution divisibility constraint feature to support special models' integer requirements for resolution
    - `divisible_mode` (dropdown): Rounding method (default: `Disabled`)
        - `Disabled`: Disable divisibility adjustment
        - `Nearest`: Round to nearest multiple
        - `Up`: Round up
        - `Down`: Round down
- Resolution offset feature, allowing additional adjustments to the final width and height

### 2. 🛠️ Enhanced `XResolution` Node
- Image resolution divisibility constraint feature to support special models' integer requirements for resolution
    - `divisible_mode` (dropdown): Rounding method (default: `Disabled`)
        - `Disabled`: Disable divisibility adjustment
        - `Nearest`: Round to nearest multiple
        - `Up`: Round up
        - `Down`: Round down
- Resolution offset feature, allowing additional adjustments to the final width and height


`mutter`:
    Actually, I wanted to create the image resize node when I first added the resolution node, but for some reason I forgot about it. And I haven't been updating my image-related workflows during this period, so I only remembered it now😅
    Uh... but I feel like there might be something else I forgot to do🤔
</details>

---

## 🎉 v1.4.0
<details>

### 1. ⭐ 新增 `XWorkflowSave_Extension` 网页扩展 (*XWorkflowSave_Extension.js*)
- 从 ComfyUI 网页界面直接捕获完整工作流元数据
- `XWorkflowSave` 节点会自动调用此网页扩展

### 2. ⭐ 新增 `xworkflowsave_api` 自定义 API (*xworkflowsave_api.py*)
- 将 `XWorkflowSave_Extension` 网页扩展捕获的完整工作流元数据通过 API 传递给 `XWorkflowSave` 节点使用
- `XWorkflowSave` 节点会自动调用此 API

### 3. ⭐ 新增 `XFitView` 网页扩展 (*XFitView.js*)
- 打开 ComfyUI 网页界面或载入新工作流时，自动执行 ComfyUI 网页界面原生的`适应视图`功能
- 支持 3 种模式 (默认为：`never` 从不):
    - `first` (仅首次 / First time only) 模式：同一会话中相同工作流只适应一次（推荐，ComfyUI 网页界面刷新后重置）
    - `always` (每次都适应 / Every time) 模式：每次加载或切换工作流都适应视图
    - `never` (从不 / Never) 模式：禁用自动适应
- 通过 ComfyUI 设置页面更改设置
    - ComfyUI 网页界面 ➡️ 设置 (齿轮图标) ➡️ ♾️ Xz3r0 ➡️ XFitView
    - 支持中英本地化
<img src="https://raw.githubusercontent.com/Xz3r0-M/Xz3r0/refs/heads/main/XFitView.png" alt="XFitView" width="500">

### 4. 🛠️ 增强 `XWorkflowSave` 节点
- 新增 3 种 JSON 保存模式：Auto, Standard, FullWorkflow, Prompt+FullWorkflow (默认为：`Auto` )
- `Auto` 模式默认会优先使用 `Prompt+FullWorkflow` 模式，不可用时自动回退到 `Standard` 模式以保证兼容性
- `Standard` 模式使用 ComfyUI 标准后端 API 来获取工作流元数据 (prompt + 标准 workflow), 优点：ComfyUI 官方 API 支持，缺点：标准 workflow 工作流元数据不完整 (`note` 和 `markdown note` 节点不保存在元数据中❌)
- `FullWorkflow` 模式使用专门创建的网页扩展 `XWorkflowSave_Extension.js` 来捕获前端网页中更为完整的工作流元数据。优点：数据完整性与 ComfyUI 网页界面原生的保存工作流功能 `Save` 和 `Save As` 所一致 (`note` 和 `markdown note` 节点能够保存在元数据中✅), 缺点：依赖网页扩展并且非 ComfyUI 官方原生支持 (如果 ComfyUI 官方将来改动相关网页代码可能会导致出错)
<img src="https://raw.githubusercontent.com/Xz3r0-M/Xz3r0/refs/heads/main/savetip.png" alt="Button" width="200">

- `Prompt+FullWorkflow` (优先推荐) 模式使用 ComfyUI 标准后端 API 来获取 prompt 字段元数据，以及使用 `XWorkflowSave_Extension.js` 网页扩展来捕获前端网页中完整的工作流元数据，优点：所有模式中最为完整的工作流元数据，缺点：依赖网页扩展并且非 ComfyUI 官方原生支持
- 新增 `工作流信息` 字符串输出端口，可以检查保存信息

### 5. 🛠️ 增强 `XMetadataWorkflow` 网页工具
- 支持完整工作流数据的 JSON:
    - ✅ ComfyUI 网页界面原生的保存工作流功能 `Save` 和 `Save As` 所保存的 JSON (自动保存在 ComfyUI 目录下 `user\default\workflows`)
    - ✅ `XWorkflowSave` 节点的 `FullWorkflow` 模式保存的 JSON
    - ✅ `XWorkflowSave` 节点的 `Prompt+FullWorkflow` 模式保存的 JSON (推荐，合并得到最为完整的工作流元数据可视化)
- 支持 `FullWorkflow` 元数据中的 `note` 和 `markdown note` 节点显示
- 为节点内的长内容添加滚动条
- 为节点内的超长内容添加虚拟滚动以提升网页浏览性能
- 新增 侧边栏的隐藏/展开功能按钮
- 新增 复制节点名称功能按钮 `📋` (节点窗口标题栏)
- 新增 `Ctrl + 鼠标左键` 框选多个节点并移动功能 (双击空白处 或 按 `ESC` 键取消框选)
- 新增节点窗口四周拉伸功能
- 新增节点连接线首尾的圆点
- 调整节点连接线位置为节点窗口的边框
- 修正一些之前在硬编码中还没有被本地化的文字
- 优化和修复一些 BUG

### 6. 🛠️ 增强 `♾️ XFloatingWindow` 浮动窗口
- 新增 窗口透明度功能滑动条 (标题栏)
- 新增 窗口最大化和复原按钮 `↕️` (标题栏)
- 新增 窗口四周拉伸和限制尺寸功能
- 新增 `Alt + 鼠标左键` 可直接拖动浮动窗口
- 优化和修复一些 BUG
- 支持中英本地化

### 注意：
- `XMetadataWorkflow` 网页工具对于使用自行创建前端界面的第三方自定义节点是不兼容的 (网页工具只会显示存在于元数据中的内容)
- 从 `v1.3.0` 到 `v1.4.0` 新增的 (代码) 功能和节点以及工具我没有做完整测试，代码很可能有问题，但我需要缓一缓 (i need a doctor, call me a doctor😇)

---

### 1. ⭐ Added `XWorkflowSave_Extension` Web Extension (*XWorkflowSave_Extension.js*)
- Captures complete workflow metadata directly from ComfyUI web interface
- `XWorkflowSave` node automatically calls this web extension

### 2. ⭐ Added `xworkflowsave_api` Custom API (*xworkflowsave_api.py*)
- Passes complete workflow metadata captured by `XWorkflowSave_Extension` web extension to `XWorkflowSave` node via API
- `XWorkflowSave` node automatically calls this API

### 3. ⭐ Added `XFitView` Web Extension (*XFitView.js*)
- Automatically executes ComfyUI's native `Fit View` function when opening ComfyUI web interface or loading new workflows
- Supports 3 modes (default: `never` Never):
    - `first` First Time Only (reset after page refresh): Fits only once per session for the same workflow (recommended, resets after ComfyUI page refresh)
    - `always` Every time: Fits view every time a workflow is loaded or switched
    - `never` Never: Disables auto-fit
- Change settings via ComfyUI settings page
    - ComfyUI Web Interface ➡️ Settings (gear icon) ➡️ ♾️ Xz3r0 ➡️ XFitView
    - Supports Chinese and English localization
<img src="https://raw.githubusercontent.com/Xz3r0-M/Xz3r0/refs/heads/main/XFitView.png" alt="XFitView" width="500">

### 4. 🛠️ Enhanced `XWorkflowSave` Node
- Added 3 JSON save modes: Auto, Standard, FullWorkflow, Prompt+FullWorkflow (default: `Auto`)
- `Auto` mode prioritizes `Prompt+FullWorkflow` mode, automatically falls back to `Standard` mode when unavailable to ensure compatibility
- `Standard` mode uses ComfyUI's standard backend API to get workflow metadata (prompt + standard workflow). Pros: ComfyUI official API support. Cons: Standard workflow metadata is incomplete (`note` and `markdown note` nodes are not saved in metadata ❌)
- `FullWorkflow` mode uses the specially created web extension `XWorkflowSave_Extension.js` to capture more complete workflow metadata from the frontend. Pros: Data completeness matches ComfyUI's native `Save` and `Save As` workflow functions (`note` and `markdown note` nodes can be saved in metadata ✅). Cons: Depends on web extension and is not officially supported by ComfyUI (may break if ComfyUI changes related web code in the future)
<img src="https://raw.githubusercontent.com/Xz3r0-M/Xz3r0/refs/heads/main/savetip.png" alt="Button" width="200">

- `Prompt+FullWorkflow` (Recommended) mode uses ComfyUI's standard backend API to get prompt field metadata, and uses `XWorkflowSave_Extension.js` web extension to capture complete workflow metadata from the frontend. Pros: Most complete workflow metadata of all modes. Cons: Depends on web extension and is not officially supported by ComfyUI
- Added `Workflow Info` string output port for checking save information

### 5. 🛠️ Enhanced `XMetadataWorkflow` Web Tool
- Supports JSON with complete workflow data:
    - ✅ JSON saved by ComfyUI's native `Save` and `Save As` workflow functions (automatically saved in `user\default\workflows` under ComfyUI directory)
    - ✅ JSON saved by `XWorkflowSave` node's `FullWorkflow` mode
    - ✅ JSON saved by `XWorkflowSave` node's `Prompt+FullWorkflow` mode (recommended, merges to get the most complete workflow metadata visualization)
- Supports display of `note` and `markdown note` nodes from `FullWorkflow` metadata
- Added scrollbars for long content within nodes
- Added virtual scrolling for extremely long content to improve web browsing performance
- Added sidebar hide/expand toggle button
- Added copy node name button `📋` (node window title bar)
- Added `Ctrl + Left mouse button` box selection for multiple nodes and move function (double-click blank area or press `ESC` to cancel selection)
- Added node window edge resizing function
- Added dots at the beginning and end of node connection lines
- Adjusted node connection line positions to node window borders
- Fixed some previously hardcoded text that wasn't localized
- Optimized and fixed some bugs

### 6. 🛠️ Enhanced `♾️ XFloatingWindow` Floating Window
- Added window transparency slider (title bar)
- Added window maximize and restore button `↕️` (title bar)
- Added window edge resizing and size limiting function
- Added `Alt + Left mouse button` to directly drag floating window
- Optimized and fixed some bugs
- Supports Chinese and English localization

### Notes:
- `XMetadataWorkflow` web tool is incompatible with third-party custom nodes that use their own frontend interfaces (the tool will only display content that exists in metadata)
- New features, nodes, and tools added from `v1.3.0` to `v1.4.0` have not been fully tested, code may have issues, but I need a break (i need a doctor, call me a doctor😇)
</details>

---

## 🎉 v1.3.0
<details>

### 1. ⭐ 新增 `XWorkflowSave` (工作流元数据 JSON 文件保存节点)
- 将 ComfyUI 工作流元数据保存为 JSON 文件 (适配 `XMetadataWorkflow`)
- 同时保存 prompt 和 workflow 字段的工作流元数据
- ComfyUI 的网页导出功能的 JSON 文件只有 workflow 字段而缺少 prompt 字段，workflow 字段的元数据中只有节点的参数值缺失了参数名，这是制作这个节点的原因
- `XAudioSave` 和 `XVideoSave` 在保存文件时并没有嵌入工作流元数据，推荐配合这个新节点

### 2. ⭐ 新增 `XMetadataWorkflow` (简易的工作流元数据可视化查看工具)
- 读取文件的 prompt 字段工作流元数据进行可视化查看数据，可以在缺失节点或不使用 ComfyUI 的情况下更好的查看工作流中绝大部分节点的参数数据，有一些节点和数据没有保存在 prompt 字段就不会显示
- 支持加载多种文件格式：PNG 图像，Latent 文件 (`XLatentSave`), JSON 工作流文件 (`XWorkflowSave` 生成的带有 prompt 字段的 JSON)
- 在 ComfyUI 页面中点击顶部菜单栏的 ♾️ 按钮打开浮动窗口，或使用浏览器打开`web\XMetadataWorkflow.html`独立使用
- 中英双语
- 暗黑和明亮界面
- 这是一个简易且粗糙的网页工具，使用时可能会遇到很多 BUG😜

### 3. ⭐ 新增 `XDateTimeString` 日期时间标识符字符串节点
- 使用日期时间标识符获取时间然后输出为字符串
- 可以提供给本身不支持日期时间字符串的节点用作文件名称或其他需要获取时间的文字内容

### 4. 🛠️ 为 `XImageSave` 和 `XAudioSave` 以及 `XVideoSave` 节点添加进度条
- 这 3 个节点处理文件时可能花费时间较长，为它们添加进度条后，不再是原来那样运行时看起来卡住了

### 5. 🪛 修改所有节点的分类
- 提升工作流体验的节点现在归类在 `Workflow-Processing`
- 处理文件的节点现在归类在 `File-Processing`

---

### 1. ⭐ Added `XWorkflowSave` (Workflow Metadata JSON File Save Node)
- Saves ComfyUI workflow metadata as JSON files (compatible with `XMetadataWorkflow`)
- Saves workflow metadata containing both prompt and workflow fields
- ComfyUI's web export function only includes the workflow field but lacks the prompt field, and the workflow field metadata only contains node parameter values without parameter names - this is why this node was created
- `XAudioSave` and `XVideoSave` do not embed workflow metadata when saving files, so using this new node is recommended

### 2. ⭐ Added `XMetadataWorkflow` (Simple Workflow Metadata Visualization Tool)
- Reads the prompt field workflow metadata from files for visual data viewing, allowing better viewing of most node parameter data in workflows when nodes are missing or ComfyUI is not being used; some nodes and data not saved in the prompt field will not be displayed
- Supports loading multiple file formats: PNG images, Latent files (`XLatentSave`), JSON workflow files (JSON with prompt field generated by `XWorkflowSave`)
- Click the ♾️ button in the top menu bar on the ComfyUI page to open the floating window, or use a browser to open `web\XMetadataWorkflow.html` for standalone use
- Chinese and English support
- Dark and light themes
- This is a simple and rough web tool, you may encounter many BUGs when using it 😜

### 3. ⭐ Added `XDateTimeString` (DateTime Identifier String Node)
- Uses datetime identifiers to get time and output as string
- Can be provided to nodes that don't natively support datetime strings for use as filenames or other text content requiring time information

### 4. 🛠️ Added progress bars to `XImageSave`, `XAudioSave`, and `XVideoSave` nodes
- These three nodes may take longer to process files. With progress bars added, they no longer appear to be stuck when running

### 5. 🪛 Changed categorization for all nodes
- Nodes that enhance workflow experience are now categorized under `Workflow-Processing`
- File processing nodes are now categorized under `File-Processing`
</details>

---

## 🎉 v1.2.0
<details>

### 1. 🛠️ 增强 `XAudioSave`
- 将节点原先的音频音量标准化和峰值限制处理方式转为使用 FFmpeg (loudnorm 滤镜), 以提高对多声道 (比如 5.1 和 7.1) 音频的兼容性，原先所使用的依赖 `pyloudnorm` 也不再需要了，目前项目只需要安装 `ffmpeg-python` 这一个依赖以及在本机安装 FFmpeg (太棒了😌)
- FFmpeg 的处理所需时间会比之前的方式慢 (需要 2 次处理 Two-pass), 但是对目标值会更精准
- 音频文件从原先的 16 位 WAV(PCM 16-bit) 提升为更高质量的 32 位浮点 WAV(PCM 32-bit float), 但是文件也相应的更大了 (向您的硬盘致敬🫡)
- 移除了原先的简单限制 (Simple Peak) 模式，现在改为选择是否开启 `峰值限制`(True Peak), 默认为：`true`(开启)
- 新增压缩器 (acompressor 滤镜) 和开关按钮，压缩器可以选择三种压缩预设：快速/平衡/缓慢，压缩器开关默认为：`false`(关闭)
- 新增自定义压缩器的压缩比和开关按钮，当开启时自定义的压缩比值会替代压缩预设所使用的压缩比值
- LUFS 目标值改为：`-14.1`, 峰值限制目标值改为：`-1.1`（增加 0.1 是因为有些情况下 loudnorm 滤镜处理后的音频会有偏差）

`碎碎念`:
    不再使用 `pyloudnorm` 是因为我测试发现对多声道音频会报错，尝试修复无果所以换成了 FFmpeg, 但 FFmpeg 并不是没有问题的，实际上 loudnorm 滤镜 本身对一些参数有 (莫名其妙的) 硬绑定，导致无法完全符合我的 (传统音频插件处理流程) 想法，来来回回好几天尝试不同方案和解决奇怪的 BUG, 我在这个节点上花了 1 亿 Tokens, 是的，就是 1 亿，谢谢你 FFmpeg🫠

### 2. 🧬 规范化所有节点的代码
- 呃，真的规范了吗...?

---

### 1. 🛠️ Enhanced `XAudioSave`
- Changed the node's audio volume normalization and peak limiting processing to use FFmpeg (loudnorm filter) to improve compatibility with multi-channel audio (e.g., 5.1 and 7.1). The previously used dependency `pyloudnorm` is no longer needed. Now the project only requires installing `ffmpeg-python` as a dependency and having FFmpeg installed locally (Awesome 😌)
- FFmpeg processing takes longer than the previous method (requires two-pass processing), but achieves more accurate target values
- Audio files upgraded from 16-bit WAV (PCM 16-bit) to higher quality 32-bit float WAV (PCM 32-bit float), but files are correspondingly larger (Salute to your hard drive 🫡)
- Removed the previous Simple Peak mode, now changed to a toggle for `Peak Limiting` (True Peak), default: `true` (enabled)
- Added compressor (acompressor filter) and toggle button. Compressor offers three compression presets: Fast/Balanced/Slow. Compressor toggle default: `false` (disabled)
- Added custom compressor ratio and toggle button. When enabled, custom ratio values override the compression preset's ratio
- LUFS target value changed to `-14.1`, peak limiting target value changed to `-1.1` (because in some cases audio processed by loudnorm filter has deviations)

`mutter`:
    Stopped using `pyloudnorm` because I found it errors with multi-channel audio during testing. Tried to fix it but failed, so switched to FFmpeg. However, FFmpeg is not without issues - actually the loudnorm filter has some (inexplicable) hard bindings on certain parameters, making it impossible to fully match my (traditional audio plugin processing workflow) ideas. Went back and forth for several days trying different solutions and solving weird bugs. I spent 100 million Tokens on this node. Yes, 100 million. Thank you FFmpeg 🫠

### 2. 🧬 Standardized code for all nodes
- Uh, did I really standardize it...?
</details>

---

## 🎉 v1.1.0
<details>

- 本次更新节点功能没有变化

### 1. 📝 将版本号改为`1.1.0`
- 未来版本号的前两位数字表示主要功能更新 (新增节点 或 增强节点功能), 最后一位数字表示次要更新 (一般为修复 BUG)

### 2. 🪛 更改节点注册方式
- 放弃项目之前使用的节点自动注册方式改为更偏标准的节点注册方式 (尝试提高兼容性)

---

- No changes to node functionality in this update

### 1. 📝 Changed version number to `1.1.0`
- In the future, the first two digits of the version number will indicate major feature updates (new nodes or enhanced node functionality), and the last digit will indicate minor updates (generally bug fixes)

### 2. 🪛 Changed node registration method
- Abandoned the previous automatic node registration method in favor of a more standard node registration approach (attempting to improve compatibility)
</details>

---

## 🎉 v1.0.3
<details>

### 1. ⭐ 新增 `XAudioSave` (音频保存节点)
- 无损 16 位 WAV
- 多种采样率 (44.1kHz, 48kHz, 96kHz, 192kHz)
- 音量标准化 (使用 LUFS 响度标准)
- 音量峰值限制 (Simple Peak, True Peak)

### 2. 🛠️ 增强 `XMath`
- 添加高优先级并支持接收整数和浮点数的 输入 A/B 以及对应的 开关按钮
- 添加 交换 A/B 数值 开关按钮

### 3. 🛠️ 增强 `XStringGroup`
- 添加`无`, `逗号 + 空格`, `句号 + 空格`三种分隔方式，并调整分隔方式默认为`无`

### 4. 🪛 修改 `XVideoSave`
- FFmpeg 对音频流不再转码而是改为直接复制接收到的音频流，以兼容`XAudioSave`输出的高品质 WAV 音频合并到视频中

---

### 1. ⭐ Added `XAudioSave` (Audio Save Node)
- Lossless 16-bit WAV
- Multiple sample rates (44.1kHz, 48kHz, 96kHz, 192kHz)
- Volume normalization (using LUFS loudness standard)
- Volume peak limiting (Simple Peak, True Peak)

### 2. 🛠️ Enhanced `XMath`
- Added high-priority Input A/B that supports both integers and floats with corresponding toggle buttons
- Added Swap A/B Values toggle button

### 3. 🛠️ Enhanced `XStringGroup`
- Added three separator options: `None`, `Comma + Space`, `Period + Space`, and changed default separator to `None`

### 4. 🪛 Modified `XVideoSave`
- FFmpeg now directly copies received audio streams instead of transcoding to better support merging high-quality WAV audio from `XAudioSave` into videos
</details>

---

## 🎉 v1.0.2
<details>

### 1. ⭐ 新增 `XStringGroup` (字符串组合节点)
- 5 个多行字符串输入框
- 支持多种分隔方式的自定义分隔
- 提供字符串的多种输出端口 (带自定义分隔的全部字符串，选择的字符串，单独的 1-5 字符串)

---

### 1. ⭐ Added `XStringGroup` (String Group Node)
- 5 multi-line string input fields
- Supports custom separators with multiple separator options
- Provides multiple string output ports (all strings with custom separator, selected string, individual strings 1-5)
</details>
