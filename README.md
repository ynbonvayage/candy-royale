# 🍬 Candy Royale

**Play now → https://ynbonvayage.github.io/candy-royale/**

> **In one line:** Each player tears open a random bag of candies, secretly lines them up, and takes turns calling colors to eat the other's candies. Lose them all and you're out!

<p align="center"><img src="docs/en-1-start.jpg" width="640" alt="Start screen"></p>

Two players, two phones, one room. It runs in the browser, with nothing to download and no sign-up.

## How to play

**1. Create or join a room.** One player taps **🍬 Create a room** and becomes the host. The friend enters the 6-character code, or just opens the invite link.

<p align="center"><img src="docs/en-2-invite.jpg" width="560" alt="Invite page with the room code"></p>

**2. The host sets the rules.** Only the host picks the game, deduction mode, how much of each bag is shown, peeking, gold candy and the memory helper. The friend waits and plays by them.

<p align="center"><img src="docs/en-3-rules.jpg" width="560" alt="Host picks the rules while the friend waits"></p>

| Game | Rule |
|---|---|
| **Behead** (default) | Find the first candy of that color from the front. It and everything before it are eaten. |
| **One by one** | Only the front counts. Call its color and that one candy is eaten. |
| **Cut the tail** | Find the first candy of that color from the front. It and everything after it are eaten. |

**3. Open your bag and line up.** You get 15 random candies in 6 colors, and a bag may be missing some colors. Drag candies, or tap two to swap them. #1, closest to you, is the front. Then lock in.

<p align="center"><img src="docs/en-4-bag.jpg" width="560" alt="Opening the bag and arranging candies"></p>

**4. Take turns calling colors.** A coin toss picks who goes first. The first player calls **once**, then each player gets **2 calls in a row**, so going first isn't an edge. After lock-in, the host's **bag reveal** setting decides what you learn about the other bag: nothing, **which colors it has** (default), or the count of each color. In **deduction mode** (default), each call tells you hit or miss, but **never how many were eaten**. Only the player who got eaten sees that, with candies flying into the trash can. If the host allows it, each player can also **peek at the opponent's front once per game** and still make their call that turn. The opponent isn't told. With the memory helper on, your color buttons show your call record (✓ hit, ✗ miss). Turn deduction mode off for pure blind guessing. With **gold candy** on, each player marks one candy ⭐ while lining up (tap "⭐ Move gold", then a candy). If your gold candy gets eaten, you lose on the spot, even with candies left. It's part of your locked fingerprint, so it's checked at the end like everything else.

<p align="center"><img src="docs/en-5-game.jpg" width="560" alt="In game: the eaten player sees the hit, the caller doesn't"></p>

**5. Last one with candies wins.** Both lines are revealed, and every answer is checked against the fingerprints swapped at the start.

<p align="center"><img src="docs/en-6-end.jpg" width="560" alt="End screen with both lines revealed and verified"></p>

<details>
<summary><b>Features</b></summary>

- **Fair play:** Candies are drawn with the browser's cryptographic RNG. At the start, players swap only a SHA-256 fingerprint of their line. At the end, lines are revealed and every answer is checked automatically, so cheating shows up. How many candies were eaten is never sent over the network.
- **Peer-to-peer** (WebRTC): game data goes straight between the two devices. Two players per room. A third person gets "Room is full".
- **Drop-proof:** If you refresh, lose your connection or background your phone, you're taken back into the same game. Only the original friend can retake the seat. If someone closes the page, the other player is told. After 20 seconds the room opens up again.
- **Voice chat:** Either player can ask, and once the other agrees, both mics go live. Your mic switches off automatically if your friend leaves.
- **Two languages:** English and Chinese, switchable at any time, even mid-game.
- Music and sound effects each have their own toggle.

</details>

<details>
<summary><b>Tech</b></summary>

A single static `index.html` (HTML + CSS + vanilla JS, no build step), hosted on GitHub Pages. Networking uses [PeerJS](https://peerjs.com/) for WebRTC signaling. Sounds and music are synthesized with the Web Audio API.

</details>

---

<details>
<summary><b>🍬 糖果大逃杀 · 中文说明（点击展开）</b></summary>

**在线玩 → https://ynbonvayage.github.io/candy-royale/**

> **一句话介绍**：两个人各拆一袋随机彩豆，偷偷排好队，轮流喊颜色去吃对方的豆子，谁的豆子先被吃光谁就输！

<p align="center"><img src="docs/zh-1-start.jpg" width="640" alt="开始界面"></p>

两个人、两台手机、一个房间。打开网页就能玩，不用下载，也不用注册。

### 怎么玩

**1. 开房或加入。** 一个人点 **🍬 开新房间**，成为房主。朋友输入 6 位房间号，或者直接点开邀请链接。

<p align="center"><img src="docs/zh-2-invite.jpg" width="560" alt="邀请页"></p>

**2. 房主定规则。** 只有房主能选玩法、推理模式、开局亮袋子、偷看排头、金糖豆和记忆辅助，朋友等着，按房主的规则玩。

<p align="center"><img src="docs/zh-3-rules.jpg" width="560" alt="房主选规则，朋友等待"></p>

| 玩法 | 规则 |
|---|---|
| **斩首**（默认） | 从排头往后找第一颗这个颜色，从排头到它全部吃掉。 |
| **逐颗吃** | 只看排头。喊中排头的颜色，就吃掉排头这一颗。 |
| **断尾** | 从排头往后找第一颗这个颜色，它和后面到队尾的豆子全部吃掉。 |

**3. 拆袋排队。** 每人随机拿到 15 颗、6 种颜色的豆子，不一定六种都有。拖动或点两颗交换来排顺序，离你最近的第 1 颗是排头。排好后锁定。

<p align="center"><img src="docs/zh-4-bag.jpg" width="560" alt="拆袋排阵容"></p>

**4. 轮流喊颜色。** 掷硬币决定先手。先手只喊 **1 次**，之后两人轮流各**连喊 2 次**，抵消先手优势。锁定后，房主的**开局亮袋子**设置决定你能看到对方袋子多少：不公开、**只看有哪些颜色**（默认）、或者颜色+数量。**推理模式**（默认）下，每次喊色会告诉你命中没有，但**永远不说吃了几颗**，只有被吃的人自己看得到，豆子会飞进垃圾桶。房主打开偷看的话，每人每局还能**偷看一次对方排头**，看完接着喊，对方不会知道。打开记忆辅助时，颜色按钮上会显示你的喊色记录（✓ 命中，✗ 没中）。关掉推理模式就是全盲猜。打开**金糖豆**的话，排队时每人选一颗糖豆当金糖豆 ⭐（点“⭐ 换金糖豆”再点一颗），它被吃掉就直接输，哪怕还剩别的豆子。金糖豆的位置也锁进了开局指纹，结束时一样会核对。

<p align="center"><img src="docs/zh-5-game.jpg" width="560" alt="对局中：被吃的一方看得到，喊的一方看不到"></p>

**5. 豆子留到最后的人赢。** 结束后公开双方阵容，并用开局交换的指纹核对每一次回答。

<p align="center"><img src="docs/zh-6-end.jpg" width="560" alt="结算：公开阵容并核对"></p>

### 特色
- **公平**：每颗豆子都用浏览器的加密随机数抽取。开局时双方只交换阵容的加密指纹（SHA-256），结束后自动公开阵容、核对每次回答，谁耍赖会直接显示出来。吃了几颗的信息从来不经过网络。
- **点对点联机**（WebRTC）：对局数据只在两台设备之间传。一个房间只能两个人，第三个人会看到"房间满啦"。
- **掉线自动回来**：中途刷新页面、网络断了或手机切到后台，回来后会自动接着这一局。只有原来的朋友能回到座位。如果有人关掉页面，对方会收到提示，20 秒后房间重新开放。
- **开麦聊天**：任意一方申请，对方同意后双方同时开麦。朋友离开时麦克风会自动关掉。
- **中英双语**：随时切换，对局中切也会立刻生效。
- 音乐和音效可以分别开关。

### 技术
单个静态 `index.html`（HTML + CSS + 原生 JS，无需构建），托管在 GitHub Pages。联机用 PeerJS 做 WebRTC 信令，音效和音乐由 Web Audio API 实时合成。

</details>
