---
description: "为 DSH 网页版与桌面端提供节日壁纸、主题效果、透明度调节和自定义主题。需 DSH >=0.2.1-rc.3 <0.5.0；使用自定义远程壁纸时，客户端会连接壁纸所在的图片服务。"
kind: "package-bundle"
---

# @tinyforge/dsh-theme

![license](https://img.shields.io/badge/license-MIT-blue)
![npm](https://img.shields.io/npm/v/@tinyforge/dsh-theme?label=npm)
![downloads](https://img.shields.io/npm/dm/@tinyforge/dsh-theme?label=downloads)
![DSH Web Plugin](https://img.shields.io/badge/DSH_Web_Plugin-yes-brightgreen)
![DSH tested up to](https://img.shields.io/badge/DSH_tested_up_to-0.3.0--rc.1-blue)

[English](README.md) | 中文

## 概述

**WJ 星耀主题**适用于 DSH 网页版与桌面端，提供八款节日主题、对应壁纸、配色和预览，并支持透明度调节与自定义主题。通用主题接口让新增主题复用同一套效果层。金耀财神还包含金色界面强调、玻璃表面、授权显示字体和光影效果。插件及主题选择保存在配置档案中，DSH 升级后仍会保留。使用自定义远程壁纸时，客户端会连接壁纸所在的图片服务。

## 页面预览

<p align="center"><img src="assets/dsh-theme-preview.webp" alt="使用金耀财神壁纸的 DSH Web 界面截图"></p>

### 主题图库

<p align="center"><img src="assets/dsh-theme-gallery-preview.webp" alt="显示节日主题壁纸的 DSH 主题图库"></p>

## 主题预览

<table>
  <tr>
    <td align="center"><img src="assets/vip-dream.wallpaper.webp" alt="金耀财神壁纸" width="240"><br><strong>金耀财神</strong></td>
    <td align="center"><img src="assets/dragon-boat-festival.wallpaper.webp" alt="端午龙舟壁纸" width="240"><br><strong>端午龙舟</strong></td>
    <td align="center"><img src="assets/qingming-festival.wallpaper.webp" alt="清明踏青壁纸" width="240"><br><strong>清明踏青</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/qixi-festival.wallpaper.webp" alt="七夕鹊桥壁纸" width="240"><br><strong>七夕鹊桥</strong></td>
    <td align="center"><img src="assets/lantern-festival.wallpaper.webp" alt="元宵灯会壁纸" width="240"><br><strong>元宵灯会</strong></td>
    <td align="center"><img src="assets/mid-autumn-festival.wallpaper.webp" alt="中秋月境壁纸" width="240"><br><strong>中秋月境</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/halloween.wallpaper.webp" alt="万圣夜壁纸" width="240"><br><strong>万圣夜</strong></td>
    <td align="center"><img src="assets/christmas.wallpaper.webp" alt="圣诞雪境壁纸" width="240"><br><strong>圣诞雪境</strong></td>
  </tr>
</table>

## 使用本包

为 DSH 网页版或桌面端配置档案选择一种安装方式：

- **官方安装：** 打开 **设置 → 插件 → 更多 → 官方**，找到 **WJ 星耀主题**，然后安装并启用。
- **npm registry：** 运行 `dsh plugin --profile desktop add @tinyforge/dsh-theme@1.2.9`。
- **从 Git 仓库安装：** 运行 `dsh plugin --profile desktop add git+https://github.com/phoenixlucky/dsh-theme.git#main`。
- **本地安装：** 在仓库里运行 `node scripts/install-plugin.mjs --profile desktop --local <本仓库路径>`。

Windows 上 `dsh plugin remove` 会改掉依赖记录，却可能把 `link:` 的 junction 留在 profile 的 `node_modules` 里；之后再装同名包的 registry 版本就会报 `EPERM`——pnpm 顺着那个 junction 摸进仓库，要去建一条跨盘符号链接，而当前账户未必有这个权限。`scripts/install-plugin.mjs` 会先摘掉这类残留链接（只删重解析点，不动你的仓库），再交给 `dsh plugin add` 安装；可传 `--version` 或 `--local`，`--dry-run` 只报告不执行。

当前包名为 `@tinyforge/dsh-theme`，npm 上最新发布版本为 `1.2.9`。本插件兼容 DSH `0.2.1-rc.3` 及之后、低于 `0.5.0` 的版本，已在 `0.2.2-rc.5` 与 `0.3.0-rc.1` 做过界面实测；`0.4.0-rc.1` 是在静态核对主题导出与声明签名后被放宽的区间纳入，尚未在界面里实测，因此「DSH tested up to」徽章仍写 `0.3.0-rc.1`（界面实测范围仍止于 `0.3.0-rc.1`）。`@deepseek-ai/dsh-client-ui-theme` 作为 peer 依赖接受对应兼容版本。它的版本不是本插件的安装版本。请通过 `dsh plugin` 安装，让 Harness 同时记录依赖和 profile 中的 bundle 选择。

启用后，在 **设置 → 主题与壁纸**（图库现在是设置里的独立页面，排在「通用」之后）中浏览八款主题，并用「背景与效果」里的三个滑杆分别调整侧边栏透明度、对话区透明度和**毛玻璃强度**（0–100%，对所有壁纸主题生效，含内置主题）。点卡片先查看大图预览，再点「应用主题」切换；主题和这些设置保存在当前配置档案的 `dsh-theme` 插件配置中，重启后会自动恢复，并同步到加载此 Web 插件的端。内置配色设置只保存浅色、深色和系统三种值，因此壁纸主题 id 属于进程内选择：设置更新导致宿主重新采用内置配色时，插件会立即恢复已保存的主题；在外观中选择浅色、深色或系统则会替换壁纸。透明度为 0 时保留原主题表面；调高后，每个滑杆就是该区域透出的壁纸比例，两者互不影响。此前 Windows 桌面端的窗口底色会把侧边栏填充垫在对话区下面，调侧边栏会带动对话区；现在插件只摘掉那层窗口底，并补偿宿主把每个填充画两遍的叠加，13% 就真的是 13% 壁纸。图库也会同步宿主主题设置中的浅色、深色和系统选项，并保存你在三者中的选择，重启后仍使用该配色，而不会退回跟随系统。启用插件时会保留当前主题偏好，包括「系统」；如需使用金耀财神，请在图库中选择。停用插件会移除主题选择界面、八款主题和相关资源，内置的浅色、深色及系统配色仍可使用；旧设置中的 `official-vip-dream` 会迁移为金耀财神。

浏览器插件通过 `ctx.theme` 注册八款主题，并用独立的 `settings.section` 页面承载壁纸网格、透明度滑杆和自定义主题编辑器（不再塞进「通用」里的一行）；页面通过 Harness 配置表单保存并恢复第三方主题选择。主题的额外样式通过可卸载的 effect 安装。壁纸和授权字体均包含在插件包中，无需联网下载，也不依赖应用安装目录中的文件。八款内置壁纸以 WebP data URL 内嵌在客户端 bundle 里，不经过宿主插件资源路由；字体不能走那条路由，因为它只发图片，所以插件自己注册 `/theme-font` 路由，客户端探测到它之后才启用显示字体。宿主与应用都没有提供时，金耀财神保留宿主文本字体。

## 自定义主题与扩展

每款壁纸主题都是「声明式」的：只需给出两个效果输入——主题色，以及它所在的浅色或深色表面——样式表就会自动派生玻璃面板、强调色边框、悬停与选中态、滚动条着色和壁纸氛围层。因此新增一款主题不需要写任何 CSS。

- **在图库里上传：** 打开 **设置 → 主题与壁纸**，在「本地上传」区点「上传本地图片」，填写名称、图片（上传本机文件或填 `https://…`、`data:image/…`、应用内 `/…` 地址）、主题色，以及浅色/深色外观。**每个配置档案只有一张**：已存在时按钮变成「编辑本地上传」，改的就是那一张；内置的八款主题不存图片，只记录所选主题 id。这张壁纸与内置主题同屏显示、带「本地」标记，可在预览里编辑或删除，保存在 `dsh-theme` 的 `customThemes`（最多一条）中，重启后仍然可用。
- **上传本机图片：** 点「上传本地图片」，或把图片直接拖进虚线框。客户端会在浏览器里把图片解码、按最长边 2560 像素重新编码为 WebP，再转成 `data:image/webp;base64,…` 存进该壁纸的 `wallpaper` 字段：不联网、不改写别的目录、也不需要宿主提供文件接口；编辑时会显示缩略图与「尺寸 · 大小」，需要时点「移除本地图片」改回地址。原图上限 24 MB，保留透明通道；生成的 data URL 超过约 90 万字符时编码器会自动降低尺寸和质量重试。
- **从代码扩展：** 在 `lib/client.js` 的 `builtInThemes` 里加一条，或直接调用 `ctx.theme.register(createWallpaperTheme({ … }))`。字段为 `id`、`accent`、`wallpaper`、`colorScheme`，以及可选的 `surface`、`ink`、`overlay`、`labels` 和用于覆盖原始 token 的 `extraTokens`。

```js
createWallpaperTheme({
  id: "official-my-theme",
  colorScheme: "light",
  accent: "#4d91b7",   // 决定主色、边框、悬停态和氛围层
  surface: "#f6fbff",  // 玻璃面板的混合基底
  wallpaper: myWallpaperAsset,
  labels: { zh: "我的主题", en: "My theme" }
});
```

效果层只读取注册的 `--dsh-theme-accent` 和 `--dsh-theme-surface`，其余取值都以 `--dsh-theme-*` 命名空间暴露，因此主题可以按需覆盖任一派生值而不必改样式表。动效时长、悬停位移、玻璃填充、边框和壁纸氛围各自独立成 token；在 `prefers-reduced-motion` 下会关闭装饰性动效。

## 支持版本

本插件面向 DSH `0.2.1-rc.3` 及之后、低于 `0.5.0` 的版本（这些版本的 `dsh-client-ui-theme` 导出外部主题元数据字段：`0.2.x` 基于 `cordis` 4.1，`0.3.x` 基于 `cordis` 4.2，`0.4.x` 基于 `cordis` 4.3，cordis peer 区间现已一并覆盖），已在 `0.2.2-rc.5` 与 `0.3.0-rc.1` 做过界面实测；`0.4.0-rc.1` 目前只有静态核对结论（其 `dsh-client-ui-theme` 导出与声明签名同 0.3.0-rc.5 相比无破坏性变化，cordis 4.3.0 仅新增导出，客户端模块系统仍使用既有 bundle 格式），还待一次真实界面验证。超出这个范围的 DSH 版本需要使用兼容版本的插件。

## 许可

插件源代码和文档采用 MIT 许可证，详见 `LICENSE`。GuruQiuWan 显示字体另行采用 Apache-2.0 许可证，其声明和完整文本见 `assets/font-license.txt` 与 `assets/LICENSE-2.0.txt`。

## 相关文档

- [主题扩展 API](../../client/ui-theme/README.zh.md#registering-a-theme)
- [金耀财神详情](docs/DETAIL.zh.md)
