# 永无尽头的墓园 · The Everlasting Cemetery

一座没有尽头的数字墓园。在无限延伸的地图上选一个坐标，留下一座碑，写一段不超过两百字的墓志铭。

A digital cemetery without an end. Choose a coordinate, leave one stone, write an inscription of no more than two hundred characters.

**线上 · Live:** [cemetery.71lab.net](https://cemetery.71lab.net/) — 一座没有尽头的数字墓园 · a digital cemetery with no end

---

## 中文

碑不会消失，只因被记得而保持完整：

- **一人一碑**：每个网络来源只能立一座碑，残碑也算。
- **七日风化**：连续七天既没有擦亮、也没有收到花，碑化为残碑，铭文只余零星字迹。
- **重新完整**：连续擦亮七天，或累计收到七朵花，残碑重新完整。

七种语言，没有账号，没有点赞。地图用 Canvas 逐帧绘制，世界按坐标按需生成，边界在 ±10000 格。

**关于这个仓库**：只有入口页 [`index.html`](./index.html)——一个可以直接打开的静态页面，介绍这座墓园并指向线上站点。服务端（Cloudflare Worker + D1）不开源。

---

## English

A stone never disappears; it stays whole only by being remembered:

- **One stone per network source** — a weathered one still counts.
- **Seven days of silence** — no polish, no flowers for seven days, and the stone weathers; only scattered characters of the inscription remain.
- **Made whole again** — seven consecutive days of polish, or seven flowers in all, and a weathered stone becomes whole.

Seven languages. No accounts, no likes. The map is drawn frame by frame on Canvas; the world is generated on demand by coordinate, bounded at ±10000 cells.

**About this repository**: it holds only the entry page [`index.html`](./index.html) — a static page you can open directly, introducing the cemetery and pointing to the live site. The server (Cloudflare Worker + D1) is not open source.

---

## License

MIT · © 2026 71 Lab
