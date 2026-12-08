# 旅馆档案 / THE HOTEL ARCHIVE

一间没有住客、没有任务、默认没有 HUD 的第一人称旅馆漫游。现在有两间可以进入：**01 午夜酒店**，和 **02 鎏金海湾**。

**Live demo:** https://whs-blip.github.io/hotel-archive/

[![The Hotel Archive preview](assets/preview.jpg)](https://whs-blip.github.io/hotel-archive/)

## 两间旅馆

### 01 午夜酒店

一间停在零点十七分的旧酒店。琥珀回廊、翡翠浴室、307 客房与夜间会客室连成一条安静的夜班路线。

- WASD 行走
- 鼠标观察
- E 开门 / 互动
- Esc 暂停
- 可以推门、开灯、走到书桌前，没有任务栏和完成度

### 02 鎏金海湾

一条 70mm 现代主义走廊、一扇无框玻璃门，以及门后由 **EnRealWorld** 世界输出构成的 4D 画室。

- 从档案页选中 02，进入「进入 70mm」
- 鼠标点击锁定走廊视角
- Q / E 或滚轮推门；推到 **36°** 时倒影对齐
- 穿过门框进入画室
- F：对准黑色人造皮沙发时触发下陷与放气拟音
- R：返回走廊
- 画室使用固定电影机位，避免没有碰撞体的第一版出现穿墙

> 02 是桌面体验。移动端仍保留 01；没有把键盘、指针锁定和重型后处理硬塞给小屏幕。

### 03 雾松庄园

仍是概念，不提供假入口。

## 本地运行

这是已构建的静态站点，不需要安装依赖。仓库根目录运行：

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

打开 `http://127.0.0.1:4173/`。

页面运行在 GitHub Pages 的仓库子路径下，使用相对资源路径；本地根路径和 `/hotel-archive/` 子路径都已验证。

## 实现

- React 19 + TypeScript + Three.js + Vite
- 01 是程序化酒店场景，包含真实 PBR 材质、空间音频、门/灯交互和本地存档
- 02 由两部分组成：
  - `playtime-3dgs-web-cinema` 提供的 70mm 走廊、玻璃门、电影后期与沙发交互原型
  - EnRealWorld 发布的 `studio-ours-gpt61.glb` 作为门后的 4D 画室
- 02 的 36° 玻璃门使用离屏渲染与固定画室机位，避免把反射空间渲染成普通贴图
- UI 使用 V8 编辑式档案系统：近黑、旧纸、黄铜、宋体与细线

当前构建是静态前端；没有服务端、账号、云存档或多人联机。

## 项目结构

```text
index.html
assets/                 built JS/CSS and README preview
ui/                     hotel stills, archive images, paper texture
audio/                  ambient and spatial cues
scans/                  CC0 wall / wood scans
playtime/               EnRealWorld studio GLB
fonts/                  self-hosted archive fonts
.nojekyll
```

## Interaction notes

- 01 的状态保存在浏览器 localStorage；清除站点数据会失去停留位置
- 02 的走廊和玻璃门支持鼠标 + 键盘；画室为固定机位
- 体积较大的 70mm 场景只在进入 02 时初始化
- 没有 3DGS splat 资产被打包；02 不是“photoreal 3DGS 扫描”，而是一个 70mm 走廊 + GLB 4D 画室的组合

## Credits and rights

- 场景、UI、程序化材质与交互代码：项目作者
- **Poly Haven** — [Decrepit Wallpaper](https://polyhaven.com/a/decrepit_wallpaper), [Dark Paneled Wood](https://polyhaven.com/a/dark_paneled_wood) — CC0
- **ambientCG** — [Paper 001](https://ambientcg.com/view?id=Paper001) — CC0
- **EnRealWorld** — [repository](https://github.com/ZihanGuo1024/EnRealWorld) — MIT; source model `docs/assets/models/studio-ours-gpt61.glb`
- 70mm corridor / portal reference: the supplied `playtime-3dgs-web-cinema` prototype
- Audio recordings: see [CREDITS.md](CREDITS.md), including CC BY / CC BY-SA attributions
- Archive fonts and supplied hotel artwork: project-owner assets

The public build is shared for viewing. No separate license is granted for the project code or the owner-supplied artwork; third-party assets remain under their stated licenses.
