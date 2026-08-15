# SynifyBackPacks

**The Ultimate Customizable Backpack Plugin for Minecraft Servers**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Java](https://img.shields.io/badge/Java-8%2B-orange)](https://adoptium.net/)
[![Paper](https://img.shields.io/badge/Paper-1.16%2B-blue)](https://papermc.io/)
[![Version](https://img.shields.io/badge/version-1.0.0-brightgreen)](https://github.com/Wortar-Dev/SynifyBackPacks/releases)

---

## 📖 Introduction

**SynifyBackPacks** is a powerful, lightweight, and fully customizable backpack plugin for Spigot/Paper servers.  
It allows players to carry extra inventory space in the form of backpacks, with support for multiple currencies, GUI-based management, and deep configuration.  

Whether you run a survival, RPG, or minigame server, SynifyBackPacks adapts to your needs – and best of all, **it's completely free and open-source**!

---

## ✨ Features

- **Fully Customizable Backpacks**  
  Define unlimited backpack types with custom names, sizes, icons, and permissions.

- **Multi-Currency Support**  
  Seamlessly integrates with **Vault** (economy) and **PlayerPoints** – you can set prices per backpack in any currency.

- **Rich GUI Interface**  
  Players can open, manage, and upgrade backpacks through an intuitive inventory GUI.

- **Persistent Storage**  
  All backpack data is saved automatically (YAML or SQL, depending on your setup). Backpacks survive server restarts.

- **ItemsAdder Integration**  
  Use custom ItemsAdder items as backpack icons and filters (falls back to vanilla materials if not present).

- **Permission-Based Access**  
  Control who can use, create, or upgrade backpacks with granular permissions.

- **Automatic Update Checker**  
  Notifies server admins when a new version is available (can be disabled in config).

- **Hopper & Nesting Support**  
  Backpacks can be placed in hoppers and even nested (if allowed by your configuration).

- **Economy Chat Prompts**  
  Players can pay for upgrades or purchases directly via chat prompts.

- **Editor Mode**  
  Admins can edit backpack definitions in-game via chat-based prompts.

- **Open Source & Free**  
  The entire source code is available under the MIT license – you can modify, distribute, and use it without any restrictions.

---

## 📦 Requirements

- **Minecraft Server**: Spigot / Paper 1.16.5 or higher (1.17–1.20+ recommended)
- **Java**: 8 or higher (11+ recommended)
- **Optional dependencies** (but recommended):
  - [Vault](https://www.spigotmc.org/resources/vault.34315/) – for economy support
  - [PlayerPoints](https://www.spigotmc.org/resources/playerpoints.80745/) – for points currency
  - [ItemsAdder](https://www.spigotmc.org/resources/itemsadder.73355/) – for custom item icons

---

## 🚀 Installation

1. **Download** the latest `SynifyBackPacks.jar` from the [Releases page](https://github.com/Wortar-Dev/SynifyBackPacks/releases) (or build it from source).
2. Place the `.jar` file into your server's `plugins/` folder.
3. Restart your server (or use a plugin manager like PlugMan).
4. Edit the `config.yml` file to your liking (see [Configuration](#-configuration)).
5. Reload the plugin with `/synifybackpacks reload` or restart the server.

---

## ⚙️ Configuration

The plugin generates a `config.yml` file on first startup. Key sections:

```yaml
# General settings
license-key: ""  # (optional) for update checking – leave empty to skip

# Update checker
update-check:
  enabled: true
  url: "https://persiadevs.ir/api/check-version.php"  # default API endpoint
  debug: false

# Backpack definitions
backpacks:
  small:
    name: "Small Backpack"
    size: 27
    icon: "CHEST"
    permission: "synify.backpack.small"
    price:
      vault_money: 1000
      player_points: 50
  medium:
    name: "Medium Backpack"
    size: 36
    icon: "ENDER_CHEST"
    permission: "synify.backpack.medium"
    price:
      vault_money: 5000
      player_points: 200
  # ... define as many as you want
```

You can add as many backpack definitions as you like. Each definition supports:
- `name` – display name
- `size` – inventory rows (9, 18, 27, 36, 45, 54)
- `icon` – material or ItemsAdder item ID
- `permission` – required permission node
- `price` – cost per currency type (optional)

---

## 🎮 Commands & Permissions

| Command | Description | Permission |
|---------|-------------|------------|
| `/synifybackpacks` | Main command | `synify.admin` |
| `/synifybackpacks reload` | Reload configuration | `synify.admin` |
| `/synifybackpacks give <player> <type>` | Give a backpack to a player | `synify.admin` |
| `/synifybackpacks open` | Open your own backpack (if you have one) | `synify.user` |
| `/synifybackpacks buy <type>` | Buy a new backpack | `synify.user` |
| `/synifybackpacks list` | List available backpack types | `synify.user` |

> **Note:** All permissions are configurable. By default, players with `synify.user` can open and buy backpacks.

---

## 🛠️ For Developers / Customization

Because SynifyBackPacks is **open source** (MIT license), you are free to:

- Modify the source code to add new features.
- Change the GUI layout, messages, or logic.
- Integrate with other plugins through the provided API (e.g., `BackpackManager`, `EconomyManager`).
- Contribute back to the project via pull requests.

The code is well-structured, uses modern Java practices, and includes hooks for Vault, PlayerPoints, and ItemsAdder.  
To build from source:

```bash
git clone https://github.com/Wortar-Dev/SynifyBackPacks.git
cd SynifyBackPacks
./gradlew build   # or mvn package
```

The built JAR will be in `target/` or `build/libs/`.

---

## 🖥️ API Usage (for developers)

You can interact with the plugin programmatically:

```java
SynifyBackPacks plugin = (SynifyBackPacks) Bukkit.getPluginManager().getPlugin("SynifyBackPacks");
BackpackManager manager = plugin.getBackpackManager();
// Give a player a backpack
manager.giveBackpack(player, "small");
// Open a backpack for a player
manager.openBackpack(player, backpackId);
// ... and more
```

Check the Javadoc (if available) or the source code for full API details.

---

## ❓ FAQ

**Q: Is the plugin really free?**  
A: Yes! SynifyBackPacks is released under the MIT license – free to use, modify, and distribute.

**Q: Can I use it on a commercial server?**  
A: Absolutely. No restrictions.

**Q: Does it work with versions below 1.16?**  
A: The plugin uses modern API, so it's recommended for 1.16+. You may try it on older versions, but no guarantees.

**Q: How do I update the plugin?**  
A: Simply replace the JAR file and restart the server. Your backpack data will be preserved.

**Q: I found a bug / have a suggestion.**  
A: Please open an issue on GitHub or submit a pull request. We welcome contributions!

---

## 📜 License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

We love contributions! Whether it's bug fixes, new features, translations, or documentation improvements, feel free to:

1. Fork the repository.
2. Create a new branch for your feature.
3. Commit your changes.
4. Open a pull request.

Please ensure your code follows the existing style and includes appropriate comments.

---

## 💬 Support & Community

- **GitHub Issues**: [Report a bug](https://github.com/Wortar-Dev/SynifyBackPacks/issues)
- **Discord**: Join our [Discord server](https://persiadevs.ir) for quick help.
- **Wiki**: [Documentation Wiki]([https://persiadevs.ir/](https://persiadevs.ir/docs/page?slug=synifybackpacks-free))

---

## 🧑‍💻 Credits

- **Author**: [WortarDev](https://github.com/Wortar-Dev)
- **Libraries**: Thanks to Vault, PlayerPoints, and ItemsAdder for their APIs.

---

**Enjoy your new backpack experience!** 🎒✨
