<p align="center">
  <a href="https://onidev.site"><img src="./terminal.gif" width="798" alt="Oni BIOS boots into a retro desktop and launches oni.exe and player.exe"></a>
</p>

<p align="center">
  <a href="https://onidev.site"><img alt="OniDev" src="https://img.shields.io/badge/ONIDEV-A50053?style=for-the-badge"></a>
  <a href="https://veyauth.net"><img alt="VeyAuth" src="https://img.shields.io/badge/VeyAuth-561337?style=for-the-badge"></a>
  <a href="https://discord.com/users/1283155495129055252"><img alt="Discord · iamtherealcat" src="https://img.shields.io/badge/iamtherealcat-271B24?style=for-the-badge&amp;logo=discord&amp;logoColor=FF80BF"></a>
  <a href="mailto:iamtherealcat@web.de"><img alt="Email Oni" src="https://img.shields.io/badge/Email-271B24?style=for-the-badge&amp;logo=gmail&amp;logoColor=FF80BF"></a>
</p>

<h1><a href="https://discord.com/users/1283155495129055252"><img src="./oni.gif" width="38" height="38" align="absmiddle" alt="Oni's Discord avatar"></a> Hey, I'm Oni. You might know me as Cat.</h1>

I'm a developer from Germany. I write Windows software, build web apps and spend a lot of time figuring out why a game mechanic that looks right still *feels* wrong.

Give me a new codebase and the first thing I'll do is pick one action and follow it all the way through. What happens when you click **Activate**? Where does the request go? What does the player see if the server never answers? That's the kind of curiosity that got me into both API design and reverse engineering.

## 01　/　Developer tools

### [VeyAuth](https://veyauth.net)　·　Software licensing

I'm building both sides of the licensing workflow. Developers manage their projects in a web dashboard and integrate license checks into Windows apps through a C++ library.

One detail I care about is what happens when activation fails. A developer needs to know whether to ask the user to check their key or give the server another try. Those two cases deserve different messages.

[Explore VeyAuth](https://veyauth.net)　·　[Developer docs](https://veyauth.net/developers/docs)

<table>
<tr>
<td width="50%" valign="top">

### CodeAtlas

**Find your way around unfamiliar code.**

My idea is to drop in a project, hover over a file to see its purpose, then ask a question that spans several files. My first question is usually “Where does this app actually start?”

</td>
<td width="50%" valign="top">

### HUD Studio + Asset Studio

**Design the interface and the world behind it.**

HUD Studio is where I work on health bars, ability slots and layouts. Asset Studio takes that workflow into 3D with props, effects and animation tools for game creators.

</td>
</tr>
</table>

## 02　/　Game development

### Dungeon Doomers　·　MeyKey Games

A Roblox dungeon looter with class abilities, boss fights and rare weapons. I'm working on the journey from the town hub through places like **Whispering Woods**, right down to the moment a boss drops a sword.

I want you to recognize a rare drop before you open your inventory. The weapon model and rarity color should tell you what landed. After a few seconds, the loot should come to you so the group can keep moving.

<details>
<summary><b><img src="./aim.svg" width="18" height="18" align="absmiddle" alt=""> Orbitfall　 /　 FPS mechanics</b></summary>

I'm experimenting with movement, loadouts, weapon animations and killcams. One of the trickiest problems is getting the bullet trail, hit detection and replay to agree on where a shot landed. A tiny mismatch is obvious when you're watching it back in slow motion.

</details>

<details>
<summary><b><img src="./vr.svg" width="18" height="18" align="absmiddle" alt=""> Unity　 /　 VR movement on Quest 3</b></summary>

I'm prototyping a character that moves by pushing against the environment with its hands. My favorite test level is just a platform. With nothing else going on, it's easy to feel whether a hand slips, a push launches you too far or a landing kills your momentum.

</details>

## 03　/　My toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,cs,dotnet,py,js,react,vite,html,css,unity,lua,visualstudio&amp;perline=6&amp;theme=dark" alt="C++, C#, .NET, Python, JavaScript, React, Vite, HTML, CSS, Unity, Lua and Visual Studio">
</p>

| Area | What I use it for |
| :--- | :--- |
| **C++** | Native Windows libraries, SDKs and integration examples |
| **C# / .NET** | Desktop utilities, WinForms interfaces and Unity gameplay |
| **Python** | Discord bots, automation, data processing and API integrations |
| **JavaScript / React / Vite** | Dashboards, visual editors and browser extensions |
| **Luau / Roblox Studio** | Combat, inventories, loot systems and player interfaces |
| **IDA Pro** | Reverse engineering, tracing control flow and understanding compiled code |

<details>
<summary><b><img src="./tune.svg" width="18" height="18" align="absmiddle" alt=""> A few details I get picky about</b></summary>

- **Desktop apps** — If I change a hotkey or a preset, I want to see the result immediately.
- **Web design** — My go-to palette is near-black <code>#09090D</code> with violet <code>#9400D3</code> and electric purple <code>#AE03FF</code>. Yes, even my code explorer has themes.
- **Automation** — If a Discord bot calls an API and something fails, the person who ran the command should know what to do next.
- **Games** — I'll happily spend an evening tweaking a weapon inspect animation that most players will see for two seconds.

</details>

## 04　/　Let's build something

I'm open to collaborations, consultations and project demos. If you have an idea, send me what you're building, the platform you're targeting and the part you'd like help with. A rough sketch or a short clip works too.

**[Discord · iamtherealcat](https://discord.com/users/1283155495129055252)**　 /　 **[iamtherealcat@web.de](mailto:iamtherealcat@web.de)**　 /　 **[onidev.site](https://onidev.site)**

> I don't take requests or provide support for game cheats.

<p align="center"><sub>ONI　 /　 @iamtherealcat</sub></p>
