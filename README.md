# PermGuard 🔒

[![Minecraft Version](https://img.shields.io/badge/Minecraft-1.16.5+-brightgreen)](https://papermc.io/software/paper)
[![Java Version](https://img.shields.io/badge/java-17+-orange)](https://adoptium.net/installation/linux/)
[![GitHub Release](https://img.shields.io/github/v/release/alex2276564/PermGuard?color=blue)](https://github.com/alex2276564/PermGuard/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Zero Trust Architecture](https://img.shields.io/badge/Zero%20Trust-Architecture-blue)](https://www.nist.gov/publications/zero-trust-architecture)
[![Least Privilege Principle](https://img.shields.io/badge/Least%20Privilege%20Principle-Implemented-brightgreen)](https://en.wikipedia.org/wiki/Principle_of_least_privilege)
[![Zero Standing Privileges](https://img.shields.io/badge/Zero%20Standing%20Privileges-Implemented-brightgreen)](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-planning#zero-standing-privileges)
[![Just-in-Time Elevation](https://img.shields.io/badge/Just--In--Time%20Elevation-Implemented-brightgreen)](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-deployment#just-in-time-administration)
[![ISO/IEC 27001 & Audit Logging](https://img.shields.io/badge/ISO%2FIEC%2027001%20%26%20Audit%20Logging-Aligned-brightgreen)](https://www.iso.org/standard/27001)
[![Telegram Notifications](https://img.shields.io/badge/Telegram-Notifications-blue)](https://core.telegram.org/bots/api)
[![Text Formatting](https://img.shields.io/badge/Text%20Formatting-🌈%20MiniMessage-ff69b4)](https://docs.advntr.dev/minimessage/)
[![SLSA 3](https://slsa.dev/images/gh-badge-level3.svg)](https://slsa.dev)

**PermGuard** is a next‑generation Zero Trust security plugin for Minecraft servers. It is designed to enhance server security by temporarily revoking admin permissions upon joining the server and sending security alerts to Telegram. Unlike traditional admin password plugins, which can often be bypassed through various exploits, PermGuard implements a fundamentally more secure approach by completely removing elevated permissions on join. This helps to prevent unauthorized access and potential security breaches, even if other security measures are compromised. When an admin with elevated permissions joins the server, their permissions are removed and they are kicked from the server. The permissions can only be restored after the admin rejoins without the elevated permissions and manually re‑grants them via the console using commands like `lp user playernick permission set *`.

## ✨ Features

* **Automatic Permission Revoke:** Revokes specified permissions when an admin joins.
* **Kick on Elevated Permissions:** Kicks the admin and logs the event if elevated permissions are detected.
* **Telegram Alerts:** Sends detailed security notifications to Telegram, including information about the player, their
  IP address, and country.
* **Manual Permission Restoration:** Admins must rejoin without elevated permissions and restore them manually via
  console commands.
* **Customizable Kick Messages:** You can personalize the message shown to admins when they are kicked.
* **Logging:** Logs all permission revocation events to both the console and a file for auditing.
* **Lightweight and Efficient:** Designed to have minimal impact on server performance.
* **Shutdown Protection:** If the plugin is disabled (e.g., through Plugman), the server will automatically shut down to
  ensure no security gaps are left open.
* **Auto-Update Check:** On server start, the plugin checks for updates. If a new version is available, a notification
  is displayed in the console.
* **Modern Text Rendering:** Uses Adventure MiniMessage for sleek formatting on supported servers (Paper 1.18+), with
  automatic fallback on older versions.

## 🛡️ Why PermGuard?

One of the fundamental problems in cybersecurity is **trust factors**. Server administrators trust BungeeGuard, AuthMe/Mojang authentication, session systems, and various security plugins — but what happens when these systems are compromised?

**Real-world security incidents that affected Minecraft infrastructure:**

* **Sep 2026 — [AuthMe bypass](https://github.com/AuthMe/AuthMeReloaded/issues/3131):** Critical zero-day authentication bypass in AuthMe. A race condition in the login flow allowed an attacker to connect simultaneously as the victim's username — when the victim entered their password, the session was granted to the attacker instead, enabling a full account takeover with no password.

* **June 2025 — [BungeeGuard critical vulnerability](https://github.com/lucko/BungeeGuard/blob/master/SECURITY.md):** BungeeGuard's secret token leaked to regular players through the `LoginSuccess` packet. Introduced by a change in BungeeCord (builds 1756+) for MC 1.20.2+, the token became visible in the packet sent to the client. Any player could extract it and use it to impersonate the proxy, bypassing backend server authorization entirely

* **March 2024 — [Massive database leak](https://www.cyberdaily.au/security/10379-14gb-minecraft-data-leak-puts-players-at-risk):** A 14.8 GB Minecraft database published on a dark web forum by user "rafaelll" containing years of collected player data, server configurations, login credentials, and partial financial information from donation systems — data that will inevitably resurface in future attacks against server admins through leaked/reused passwords, ready-made malicious server builds, and social engineering.

* **2023-2024 — [UltimateServerProtector bypasses](https://www.spigotmc.org/resources/ultimateserverprotector-admins-operators-security-plugin-lightweight-and-async.105237/update?update=514856):** Multiple bypass methods were discovered and acknowledged by the developer in community chats. The incidents demonstrated that password-based verification plugins are vulnerable to sophisticated attacks, as verification logic itself can be exploited.

* **June 2023 — [Fractureiser epidemic](https://linuxsecurity.com/news/hackscracks/new-fractureiser-malware-used-curseforge-minecraft-mods-to-infect-windows-linux):** The largest mod infrastructure attack in game history. Hackers compromised major developer accounts on CurseForge and Bukkit, injecting a multi-stage infostealer virus into popular mods and modpacks (including Better Minecraft, downloaded millions of times). The malware stole passwords and other account data, which could be used for social engineering or to access accounts with reused passwords.

* **May 2022 — [LimboAuth session vulnerability](https://github.com/Elytrium/LimboAuth/releases/tag/1.0.4):** Authentication/session bypass in LimboAuth due to insecure `SQLException` handling. A private exploit existed that allowed an attacker to force a database exception during the login flow, causing the plugin to skip password verification entirely and grant a valid authenticated session.

* **June 2020 — [BungeeGuard critical vulnerability](https://github.com/lucko/BungeeGuard/blob/master/SECURITY.md):** Authentication check bypass in the BungeeGuard Spigot plugin. A flaw in the backend (Spigot/Paper) side allowed malicious users direct connections to backend servers to bypass verification entirely, as the plugin failed to validate the proxy token in custom handshakes. All releases prior to v1.2.0 were affected.

* **Feb 2020 — [Mojang session vulnerability (Leaky-Leaky)](https://github.com/nerdsinspace/leaky-leaky):** Critical authentication bypass in Mojang's legacy authentication API (`joinServer.jsp`). The API failed to validate session token ownership, accepting any valid session ID for any username. Attackers could log into their own account, obtain a valid session token, then use the legacy API to join servers under any administrator's username — bypassing license verification entirely without owning the target account. Affected all Minecraft servers using Mojang auth, including Hypixel.

* **2020s — [MITM and server impersonation on offline‑mode servers](https://www.youtube.com/watch?v=F_69ynCSJkI):** Because offline‑mode servers skip the encryption/authentication handshake (`Encryption Request` / `Encryption Response`), encryption is never enabled and no real session authentication is performed. Attackers can run malicious “logger” proxies or fake endpoints, perform man‑in‑the‑middle attacks, impersonate servers and capture passwords or session data from players. On offline servers this makes in‑game password/MFA plugins fundamentally untrustworthy as a primary security boundary — anything typed in‑game can be intercepted on the network layer.

* **Nov 2018 — [AuthMeBungee bypass](https://github.com/AuthMe/AuthMeBungee/issues/34):** Authentication bypass in AuthMeBungee. An external BungeeCord server could send a forged `AutoLogin` plugin message with any username, and AuthMeBungee would accept it without verifying the message source — granting a valid session for any account.

* **Fall 2016 — Hypixel admin account compromise:** A white-hat security researcher discovered a Mojang session token vulnerability allowing unauthorized access under any account. The researcher joined under an administrator's nickname, documented the exploit without causing damage, and immediately reported it to Hypixel founders, leading to a quick fix from Mojang.

* **2016 and earlier — [AuthMe case-sensitivity cross-plugin exploit](https://github.com/AuthMe/AuthMeReloaded/issues/55):** AuthMe's default case-insensitive matching let players log in as "Admin" against an existing "admin" account. Offline UUIDs are case-sensitive, so both received different UUIDs — but other plugins (Essentials, Vault, LuckPerms) doing case-insensitive name lookups treated them as one player, granting access to inventory, balance, and permissions.

* **2013 — [BungeeCord UUID spoofing](https://github.com/wodxgod/Griefing-Methods/blob/master/Exploitation/UUID%20Spoofing.md):** Following the introduction of the UUID system in Minecraft 1.7.2, a critical architectural vulnerability existed in BungeeCord networks. If backend sub-servers lacked proper firewall protection, they were exposed to direct outside connections. Attackers could craft custom handshake packets with spoofed UUID and IP data, bypassing the proxy entirely to join backend servers as any administrator with full OP permissions — no password required.

* **Jul 2012 — [Mojang session vulnerability](https://gist.github.com/ajvpot/3115176):** Authentication bypass in Mojang's `joinServer.jsp`. The API accepted any valid session key for any migrated username, allowing login as any player without a password.

**...many more incidents throughout Minecraft's history where PermGuard could have significantly reduced the impact on in‑game admin access.**

**The core problem isn't just vulnerabilities — it's excessive trust in third-party code** without considering compromise scenarios. Attackers can theoretically exploit these systems even today.

**So what's the solution? Who can you trust?**

## 🛡️ Zero Trust Security Model

**PermGuard** implements a **Zero Trust Architecture** for Minecraft server security — instead of relying on authentication checks, passwords, or trust assumptions, it **unconditionally revokes elevated permissions** upon every login.

### Why Zero Trust?

Traditional security plugins rely on **verification mechanisms** (passwords, 2FA, IP checks) which can be:

* 🔓 **Bypassed** through exploits (AuthMe vulnerabilities, session hijacking)
* 🔓 **Compromised** via social engineering or credential theft
* 🔓 **Circumvented** by unknown zero-day vulnerabilities

**PermGuard's approach is fundamentally different:**

> **"Never trust, always revoke"** — Permissions are removed *before* any verification, making the security model **attack-method agnostic**. Even if an attacker bypasses all authentication layers, they gain **no elevated privileges** because those privileges simply don't exist until manually restored via console.

This makes PermGuard effective against:

* ✅ **Known attack vectors** (brute force, AuthMe bypass, BungeeCord exploits)
* ✅ **Unknown future exploits** (zero-day vulnerabilities)
* ✅ **Advanced persistent threats** (compromised accounts, session hijacking)
* ✅ **Insider threats** (unauthorized access by trusted users)

## 🛡️ Security Benefits

### How PermGuard Protects Against Advanced Attacks

1. **Brute Force Attacks:** By removing permissions upon login, it prevents unauthorized access even if someone gains temporary access to an admin account.
2. **Account Compromise:** If an admin's account is compromised, the attacker won't be able to abuse their permissions as they will be revoked upon joining.
3. **Session Hijacking:** Mitigates the risk of session hijacking by ensuring that permissions are not persistently available during a hijacked session.
4. **Social Engineering:** Reduces the risk of admins being tricked into giving away their permissions.
5. **Unknown Vulnerabilities:** Helps mitigate the risks associated with unknown vulnerabilities by limiting the potential damage an attacker can do, even if they find a way to bypass other security measures.
6. **Port Exploitation / BungeeCord Hacks:** By revoking admin permissions on entry, PermGuard minimizes the potential for attackers to exploit server ports or use BungeeCord-related hacks to gain elevated privileges.
7. **AuthMe Bypass:** Even if an attacker finds a way to bypass AuthMe authentication, they won't gain immediate access to admin permissions as PermGuard will revoke them upon entry.
8. **Zero-Day Exploits:** Provides a safety net against zero-day exploits by ensuring that even if a vulnerability is exploited, the attacker will not have sustained access to admin permissions.
9. **Telegram Alerts:** If suspicious activity is detected, detailed notifications are sent to Telegram, including the player's IP and country, so you can take immediate action.
10. **Shutdown Protection:** Ensures that if the plugin is disabled, the server shuts down to prevent any security gaps from being exploited.

### Compliance with Security Standards

**Note:** The following compliance features are implemented within the PermGuard plugin itself. Your server's overall security posture still depends on your complete infrastructure, proper configuration of all components, and following security best practices across your entire system.

* **Zero Trust Architecture (NIST SP 800‑207):** Applies a deny‑by‑default philosophy to administrative access. Even if upstream authentication or network layers are bypassed, elevated permissions are not trusted and are proactively revoked, so an attacker cannot rely on standing admin privileges.
* **Least Privilege Principle (ISO/IEC 15408):** Ensures that users keep only the minimum set of permissions needed to perform their tasks. PermGuard enforces this by stripping broad or high‑risk permissions (such as `*` or admin groups) on every login.
* **Zero Standing Privileges (ZSP):** Administrators do not keep permanent elevated permissions while online. PermGuard revokes them on join, so elevated privileges only exist briefly and must be re‑granted explicitly when needed (e.g., via LuckPerms commands in the console).
* **Just‑In‑Time (JIT) elevation:** Any elevation of privileges is performed out‑of‑band via the server console or trusted automation, only at the moment it is required. There is no in‑game “always‑on” admin mode; permissions are granted just‑in‑time and then removed again on the next login.
* **Audit logging & ISO/IEC 27001 alignment:** All permission‑related events (detection of elevated permissions, automatic revocation, kicks) are logged both to the console and to a dedicated log file. This provides an audit trail that supports incident response and aligns with ISO/IEC 27001 requirements for logging and monitoring.

### TL;DR

`PermGuard implements the principle of “zero trust” — instead of relying on checks and passwords, it simply revokes permissions upon any login. This makes it effective even against unknown types of attacks, as the basic security principle works regardless of the attack method.`

## 📥 Installation

1. **Download:** Download the latest version of PermGuard from the [Releases](https://github.com/alex2276564/PermGuard/releases) page.

2. **Install:** Place the `.jar` file into your server's `plugins` folder.
   > **Important:** If you run a BungeeCord/Velocity network, install PermGuard on **all backend servers** (production, testing, hub, minigames, etc.). The plugin must be present on every server where administrators can join, as it operates at the permission check level on each individual backend server.

3. **Restart:** Restart your server to load the plugin.

4. **(Recommended) Remove overlapping in‑game “admin password” plugins:** If you previously used admin password plugins like UltimateServerProtector, OPGuard, AdminAuth, or similar password-based / in‑game MFA protection systems, you should remove them. PermGuard's Zero Trust approach makes these plugins redundant. Keep only your base authentication method (AuthMe/Mojang) for regular player login — PermGuard handles administrator permission security through a fundamentally different mechanism.

## 📜 Commands

PermGuard supports both the full command `/permguard` and the shorter alias `/pg` for all commands (requires
`permguard.command` permission).

* `/pg help` - Show help information (requires `permguard.command`)
* `/pg reload` - Reloads the plugin configuration (requires `permguard.reload` permission)

## 🛠️ Compatibility

* **Minecraft Versions:** 1.16.5 to the latest release
* **Server Software:**
  * ✅ [Paper](https://papermc.io/) (1.16.5 and newer) - **Fully Supported**
  * ✅ [Folia](https://papermc.io/software/folia) - **Fully Supported** with optimized region-aware scheduling
  * ❌ Spigot - Not supported
* **Java Version:** Java 17 or higher

## 📝 Note

**Security Implementation Design:** PermGuard uses `PlayerJoinEvent` instead of `PlayerLoginEvent` by design. This
ensures that no other plugin can accidentally or intentionally override our security checks. With `PlayerJoinEvent`,
once we detect restricted permissions and kick the player, the action cannot be cancelled or overridden by other
plugins, providing maximum security guarantee.

**Why not PlayerLoginEvent?** Although `PlayerLoginEvent` would prevent the
player from appearing in the tab list, other plugins with higher priority could potentially `allow()` the connection
after our `disallow()`, creating a security vulnerability.

**AxiomPaper Compatibility:** This plugin may interfere with the AxiomPaper plugin's functionality. AxiomPaper only
checks permissions when a player joins the server, so if you remove all permissions and then restore them while in-game,
the Axiom mod will not work properly. To make PermGuard and Axiom work together, you can grant yourself the `axiom.*`
permission on your account (and configure PermGuard not to remove it) to ensure both plugins function correctly.

**AuthMe Compatibility:** On backend servers with AuthMe plugin, AuthMe temporarily strips the vanilla OP flag (`setOp(false)`) the moment an unauthenticated player joins, before `PlayerJoinEvent` fires. This means PermGuard's `*` check won't detect OP because by the time the event handler runs, `hasPermission("*")` already returns `false`. Use LuckPerms for permissions on those servers (without AuthMe, vanilla OP works fine without LuckPerms).

**Performance Optimization:** PermGuard checks permissions synchronously during the player join event. For optimal
performance, avoid adding unnecessary permissions to the configuration file. Remove any permissions that you don't
actually need to monitor. For most admin accounts, you can simply use the wildcard permission `*` instead of listing
multiple individual permissions, as this provides comprehensive protection while maintaining efficiency.

PermGuard uses an optimized permission cache built on reload. On join it performs a single fast‑path check for the
wildcard (*) and then scans a deduplicated, immutable list of regular permissions. No parsing or reordering happens on
join.

**Native MiniMessage Support:** Plugin uses only native Kyori Adventure MiniMessage implementation without any
backporting or compatibility layers:

* **Paper 1.18+:** Full native MiniMessage support with all features including gradients, hover effects, click events,
  and advanced formatting
* **Paper 1.16-1.17:** Partial support with automatic conversion to legacy ChatColor codes. Supported features include
  basic colors (`<red>`, `<blue>`, etc.), text styles (`<bold>`, `<italic>`, `<underlined>`, `<strikethrough>`,
  `<obfuscated>`), and reset tags (`<reset>`). Advanced features like gradients and hover effects are automatically
  stripped without causing errors.

You can use the [MiniMessage Web Editor](https://webui.advntr.dev/) to test and preview your formatting. The plugin will
automatically adapt the formatting to your server's capabilities, so you can use the same configuration across different
server versions.

> Note: On Paper 1.16–1.17 there is no perfect way to get every MiniMessage feature without adding extra,
> version‑sensitive libraries. This plugin intentionally does **not** use full Adventure backports such as
`BukkitAudiences` (they require constant updates and can conflict with complex plugins like ViaVersion). Instead, legacy
> servers get a simple MiniMessage‑like formatter (colors/styles only), while modern servers use the native Paper
> Adventure stack with full features.

## 📦 Other Plugins

Also check out my other plugins for protecting your Minecraft server:

* [**LeverLock**](https://github.com/alex2276564/LeverLock)  
  *LeverLock* - a plugin to prevent rapid lever interactions, which can cause lag or be exploited for unintended game
  mechanics. Works in conjunction with **AntiRedstoneClock-Remastered**, providing comprehensive protection from
  redstone-based lag and exploits.

* [**NoMoreTNTChainCrash**](https://github.com/alex2276564/NoMoreTNTChainCrash)  
  *NoMoreTNTChainCrash* is a Minecraft plugin designed to prevent server crashes and lag caused by excessive TNT
  explosions. It achieves this by ignoring TNT before automated chain explosions can occur, while still allowing players
  to manually detonate TNT as desired.

> 🔍 **You can find more of my Minecraft plugins here:**  
> [https://github.com/alex2276564?tab=repositories](https://github.com/alex2276564?tab=repositories)

## 🆘 Support

If you encounter any issues or have suggestions for improving the plugin, please create
an [issue](https://github.com/alex2276564/PermGuard/issues) in this repository.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

Alex: <https://github.com/alex2276564>

We appreciate your contribution to the project! If you like this plugin, please give it a star on GitHub.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check
the [issues page](https://github.com/alex2276564/PermGuard/issues).

### How to Contribute

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/YourFeature`).
3. Commit your changes (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature/YourFeature`).
5. Open a Pull Request.

---

Thank you for using **PermGuard**! We hope it enhances the security of your Minecraft server significantly, making
unauthorized access and privilege abuse a thing of the past. 🎮🔒
