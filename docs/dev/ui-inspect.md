# 会话树 UI 数值调试

只在 **Debug** 构建里检查布局、试 Margin / Width 与 XAML 热重载。Release 不引用诊断或热重载程序集，不会暴露调试端口或打包多余 DLL。

## Spyglass：UI 检查器与 MCP

Avalonia 12 已移除内置 `Avalonia.Diagnostics` / `AttachDevTools()`。本仓库在 **Debug** 构建下使用开源的 **Spyglass**（`TKCode.Spyglass.Agent.Advanced` + `TKCode.Spyglass.HotReload`）：`src/Kei.Term.App/Program.cs` 仅在 `#if DEBUG` 内调用 `UseSpyglassAdvanced()`，`Kei.Term.App.csproj` 仅在 `Configuration == Debug` 时引用相关包。

一次准备：

```bash
dotnet tool install --global TKCode.Spyglass --version 0.2.3
# 升级：dotnet tool update --global TKCode.Spyglass
dotnet run --project src/Kei.Term.App/Kei.Term.App.csproj
```

Linux 上若提示找不到 `spyglass`，把 `$HOME/.dotnet/tools` 加进 `PATH`。

应用启动后默认通过本机 WebSocket（`127.0.0.1:29500`）连接 Spyglass：

| 操作 | 作用 |
| --- | --- |
| Ctrl+Shift+I（macOS Cmd+Option+I） | 唤起并置前 Spyglass 窗口（未运行则自动拉起） |
| Ctrl+Shift+C（macOS Cmd+Shift+C） | 点选应用里的控件，在元素树定位 |
| 元素 / 样式 / 资源面板 | 实时改 `Width`、`Margin`、颜色，强制 `:pointerover`/`:pressed`，查看样式级联来源，并支持一键重置（`changes_reset`） |

属性面板与资源编辑的修改只活在当前进程，不写回 `.axaml`。满意的数值要自己抄回源码。会话树箭头在 `TreeViewItem` 的控件主题里，选中行后查看其模板子节点，找 `PART_ExpandCollapseChevronContainer`（占位）和 `PART_ExpandCollapseChevron`（箭头按钮）。

### OpenCode MCP 接入

仓库根目录的 [opencode.jsonc](../../opencode.jsonc) 已配置项目级 `spyglass` MCP（执行 `spyglass mcp`）：

- 若 Spyglass GUI 已在 `127.0.0.1:29500` 运行，`spyglass mcp` 会自动转发到同一会话，AI 代理与 GUI 共享连接的应用；若未开启 GUI，`spyglass mcp` 会自行托管 hub。
- 如需限制 AI 修改属性或向终端/弹窗发送键鼠输入，可在本地覆盖命令参数加上 `--read-only` 或 `--no-input`。

## XAML 热重载

Debug 构建已无条件接入零密钥的 `TKCode.Spyglass.HotReload`。在 Spyglass GUI 或无界面 hub 运行期间保存任意 `.axaml` 文件，运行中的窗口会原地更新并保留 `DataContext`、输入文本、选中状态、滚动位置与焦点；无 `x:Class` 的样式与资源字典（如 `KeiTokens.axaml`、`KeiControls.axaml`）也会同步刷新并重应用 `{StaticResource}` 宿主：

```bash
# 方式 1：只开无界面 hub（不需要图形界面检查器时）
spyglass serve

# 方式 2：同时支持 C# 热重载与 XAML 热重载
dotnet watch run --project src/Kei.Term.App/Kei.Term.App.csproj
# 若同时开着 spyglass serve，可加 --no-watch 避免同一次 .axaml 保存被应用两次
```

Debug 构建中 `TKCode.Spyglass.HotReload` 会接管视图 `InitializeComponent` 生成并将 `x:Name` 字段转为按需查找属性，以避免 `dotnet watch` 下新增或调整 `x:Name` 触发陈旧引用。

下面这些改动热重载覆盖不了，必须停掉进程重新构建：

- `const` 字段。`UiDesignSystemService` 的 `TreeChevronSlotWidth`、`TreeChevronGap`、`TreeRailClearance`，以及 `KeiTreeLine.ArrowClearance`，都会被编译进 IL。
- 方法签名、新增字段等 .NET Hot Reload 不接受的 C# 编辑。

## 会话树调参速查

箭头占位和引导线是两套数，必须一起改。模板在 `src/Kei.Term.App/DesignSystem/KeiControls.axaml` 的 `KeiTreeViewItem`（箭头槽约第 40 行，箭头按钮约第 41–48 行）。最小值在 `src/Kei.Term.App/Services/UiDesignSystemService.cs`。连接线逻辑在 `src/Kei.Term.App/Controls/KeiTreeLine.cs`。

| 位置 | 名称 | 当前值 | 含义 |
| --- | --- | --- | --- |
| `KeiControls.axaml` | `PART_ExpandCollapseChevronContainer` | `Width="16"` `Height="16"` `Margin="0,0,6,0"` | 箭头占位槽。叶子行隐藏箭头但保留宽度，用来对齐 |
| `KeiControls.axaml` | `PART_ExpandCollapseChevron` | `Width="12"` `Height="12"` | 槽内箭头按钮，水平垂直居中。槽宽 16 时按钮相对槽左缘内缩 2px |
| `UiDesignSystemService` | `TreeChevronSlotWidth` | `16` | 与槽 `Width` 一致 |
| `UiDesignSystemService` | `TreeChevronGap` | `6` | 与槽 `Margin` 的右边距一致 |
| `UiDesignSystemService` | `TreeChevronCenterOffset` | `8` | 箭头槽左缘到中心偏移量（16 / 2 = 8px） |
| `UiDesignSystemService` | `MinimumTreeIndent(iconSize)` | `16 + 6 + icon/2` | 最小缩进。默认图标 14 时为 **29** |
| `KeiTreeLine` | `ArrowGap` | `1.5` | SecureCRT 风格间隙：竖线在展开箭头字形上下各留出的断线缝隙；横线在箭头右侧或叶子图标左侧留出的断线缝隙 |
| `KeiTreeLine` | `GetLeftmostArrowSlotCenter` | — | 竖线正穿过子项展开箭头槽中心（压线对齐）；未布局时回退父箭头轴+缩进或图标中心 |
| `KeiTokens.axaml` | `Kei.Tree.Indent` | 资源默认 `16` | 启动后被 `ApplyTreeDensity` 换成 `EffectiveTreeIndent`。默认图标 14 时最小值是 **29**，DevTools 里看到的一般不是 16 |

`EffectiveTreeIndent` 用 `max(用户缩进, MinimumTreeIndent)`。用户把缩进调得比最小值还小，生效的仍是最小值。 SecureCRT 风格下，竖线引出的 X 坐标与所有直接子项展开箭头槽的水平中心严格对齐（中心落在竖线上）。

改了箭头占位的 **宽度或右边距**，要同步改 `TreeChevronSlotWidth` / `TreeChevronGap` 与 `MinimumTreeIndent`。然后跑：

```bash
dotnet test tests/Kei.Term.Tests/Kei.Term.Tests.csproj --filter TreeGuideRenderingTests
```

只在 DevTools 里试出来的数，写回上述位置之前，连接线不会跟着变。
