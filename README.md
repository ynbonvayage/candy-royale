# 🍬 Candy Royale / 糖果大逃杀

**Play now / 在线玩 → https://ynbonvayage.github.io/candy-royale/**

> **In one line:** Each player tears open a random bag of candies, secretly lines them up, and takes turns calling colors to eat the other's candies. Lose them all and you're out!

### About the game
Candy Royale is a two-player online color-guessing battle. It runs in the browser on any phone or computer, with nothing to download and no sign-up.

1. **Create:** One player taps "🍬 Create a room" and becomes the host. Send your friend the 6-character room code or the invite link.
2. **Join:** Your friend enters the code and taps "Join", or simply opens the invite link.
3. **Set the rules:** The host picks the game and the memory helper. The friend plays by the host's rules.
4. **Open your bag:** Each player gets a random bag of 15 candies in 6 colors. The colors are random, so a bag may be missing some. Drag candies, or tap two to swap them. #1, closest to you, is the front. Lock in when you're ready.
5. **Call colors:** A coin toss decides who goes first. On your turn, call a color to eat your opponent's candies by the chosen rule.
6. **Win:** Whoever loses all their candies first is out.

### Three games
| Game | Rule |
|---|---|
| **One by one** | Only the front counts. Call its color and that one candy is eaten. |
| **Behead** (default) | Find the first candy of that color from the front. It and everything before it are eaten. |
| **Cut the tail** | Find the first candy of that color from the front. It and everything after it are eaten. |

### The twist
- **The caller never learns the result.** Only the player who got eaten knows whether a call hit, or how many candies went. Both lines are revealed at the end.
- **Memory helper** (set by the host): when on, you get a game log and called colors are greyed out. When off, it's all in your head!

### Features
- **Fair play:** Candies are drawn with the browser's cryptographic RNG. At the start, players swap only a SHA-256 fingerprint of their line. At the end, lines are revealed and every answer is checked automatically, so cheating shows up.
- **Peer-to-peer** (WebRTC): game data goes straight between the two devices, with no game server in the middle. Two players per room.
- **Drop-proof:** If you refresh, lose your connection or background your phone, you're taken back into the same game. Only the original friend can retake the seat.
- **Voice chat:** Either player can ask, and once the other agrees, both mics go live. Your mic switches off automatically if your friend leaves.
- Chinese and English. Cute cartoon style for phones and desktops. Separate toggles for music and sound effects.

## Tech
A single static `index.html` (HTML + CSS + vanilla JS, no build step), hosted on GitHub Pages. Networking uses [PeerJS](https://peerjs.com/) for WebRTC signaling. Sounds and music are synthesized with the Web Audio API.

---

<details>
<summary><b>中文说明（点击展开）</b></summary>

> **一句话介绍**：两个人各拆一袋随机彩豆，偷偷排好队，轮流喊颜色去吃对方的豆子，谁的豆子先被吃光谁就输！

### 游戏介绍
糖果大逃杀是一款两人联机的猜色对战小游戏，用手机或电脑打开网页就能玩，不用下载、不用注册。

1. **开房**：一个人点「🍬 开新房间」，成为房主。把 6 位房间号或邀请链接发给朋友。
2. **加入**：朋友填房间号，点「加入」，或者直接点开邀请链接。
3. **定规则**：房主选玩法和记忆辅助，朋友自动跟着房主的规则玩。
4. **拆袋排队**：每人随机拆一袋 15 颗彩豆，一共 6 种颜色。颜色是随机的，不一定六种都有。拖动或点选交换就能排顺序，离你最近的第 1 颗是「排头」。排好后锁定。
5. **轮流喊色**：掷硬币决定谁先喊。轮到你时，喊一个颜色，按玩法吃掉对方的豆子。
6. **胜负**：谁的豆子先被吃光，谁就输。

### 三种玩法
| 玩法 | 规则 |
|---|---|
| **逐颗吃** | 只看排头。喊中排头的颜色，就吃掉排头这一颗。 |
| **斩首**（默认） | 从排头往后找第一颗这个颜色，从排头到它全部吃掉。 |
| **断尾** | 从排头往后找第一颗这个颜色，它和后面到队尾的豆子全部吃掉。 |

### 小心机
- **喊的人永远不知道结果**：有没有喊中、吃了几颗，只有被吃的人自己知道。对局结束后才公开双方阵容。
- **记忆辅助**由房主决定。打开时显示战报，喊过的颜色会变灰；关掉就全凭自己记！

### 特色
- **公平**：每颗豆子都用浏览器的加密随机数抽取。开局时双方只交换阵容的加密指纹（SHA-256），结束后自动公开阵容，并核对每一次回答，谁耍赖会直接显示出来。
- **点对点联机**（WebRTC）：对局数据只在两台设备之间传，不经过游戏服务器。一个房间只能两个人。
- **掉线自动回来**：中途刷新页面、网络断了或手机切到后台，回来后会自动接着这一局。只有原来的朋友能回到座位，别人进不来。
- **开麦聊天**：任意一方申请，对方同意后，双方同时开麦。朋友离开时麦克风会自动关掉。
- 中英双语。可爱的卡通画面，手机和电脑都能玩。音乐和音效可以分别开关。

### 技术
单个静态 `index.html`（HTML + CSS + 原生 JS，无需构建），托管在 GitHub Pages。联机用 PeerJS 做 WebRTC 信令，音效和音乐由 Web Audio API 实时合成。

</details>
