<div align="center">

# Hi, I'm shamisen 👋

**独立开发者 · 专注极致轻量、零重依赖的原生系统工具、AI Agent 基础设施与 OpenWrt 插件**

*Building ultra-lightweight, zero-dependency native Windows tools, AI Agent MCP hubs, and OpenWrt utilities.*

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Shell-121011?style=flat-square&logo=gnubash&logoColor=white" alt="Shell" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/OpenWrt-00B5E2?style=flat-square&logo=openwrt&logoColor=white" alt="OpenWrt" />
</p>

</div>

---

## Featured Projects · 主打开源项目

| Project | Stack | Highlights | Stars |
| :--- | :---: | :--- | :---: |
| **[gemini-mcp-hub](https://github.com/shamisen-dev/gemini-mcp-hub)** | Go · Workers · Chrome Ext | 零依赖 ~10MB 单文件 Windows MCP Server（待机 `< 2 MB`），35+ 原生/自定义工具、内核级隐藏桌面零打扰 Computer Use、7 套动画主题与免费永久 Cloudflare 隧道<br/>*Zero-dependency Go MCP Server giving Gemini Web full local dev & OS-isolated Computer Use.* | ![Stars](https://img.shields.io/github/stars/shamisen-dev/gemini-mcp-hub?style=flat-square&color=16a34a) |
| **[luci-app-autosign](https://github.com/shamisen-dev/luci-app-autosign)** | Shell · OpenWrt LuCI | OpenWrt / iStoreOS 轻量定时自动签到插件（纯 Shell 零重依赖，仅 26KB），支持 cURL 导入、两步签到、Cookie 自动续期与多渠道推送日报<br/>*Ultra-light 26KB pure-Shell scheduled auto-sign LuCI plugin for OpenWrt / iStoreOS.* | ![Stars](https://img.shields.io/github/stars/shamisen-dev/luci-app-autosign?style=flat-square&color=16a34a) |
| **[NetSwitch](https://github.com/shamisen-dev/NetSwitch)** | Win32 C++17 | 原生 Windows 有线 / 无线网络一键切换工具，无第三方运行库依赖，后台常驻内存 `< 3 MB`、CPU `0.00%`，支持游戏/加速器进程联动自动切网<br/>*Native Win32 C++17 Ethernet/Wi-Fi switcher with process-triggered rules (<3MB RAM).* | ![Stars](https://img.shields.io/github/stars/shamisen-dev/NetSwitch?style=flat-square&color=16a34a) |

---

## Focus & Philosophy · 开发理念

- **Lightweight First**：尽量用原生语言（Go / Win32 C++ / 纯 Shell）写单文件工具，拒绝动辄几百 MB 的臃肿运行时。
- **Zero-Interference Automation**：做 AI Agent 与自动化工具时，默认隔离后台执行、默认安全白名单、不打扰前台工作与娱乐。
- **Open & Practical**：所有工具均来自真实日常痛点，开箱即用，欢迎提 Issue 或 PR 一起打磨。