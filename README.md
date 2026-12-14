# FalloutNew‑Cheats

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-b45309?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-16a34a?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-db2777?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0284c7?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

A modular, open‑source framework that augments the gameplay experience in **Fallout: New Vegas** by providing a set of configurable tools and enhancements. The repository contains a clean code base, documentation, and a community‑friendly workflow that makes it easy to understand, contribute, and extend the project.

---

## Design Goals

| Goal | Why it matters | How we achieve it |
|------|----------------|-------------------|
| **Modularity** | Different players have different needs – some want a quick‑start tool, others want full control over game mechanics. | Every feature is encapsulated in a *plugin* that can be enabled or disabled in the configuration file. |
| **Performance‑friendly** | The game runs on a wide range of hardware; unnecessary overhead can cause stutter or crashes. | Plugins are written in a lightweight scripting language and compiled to native code only when required. |
| **Safety & Stability** | The engine is not designed to be modified at runtime; careless changes can corrupt save files or crash the game. | All modifications are validated against a set of safety checks before being applied. |
| **Extensibility** | The community is the lifeblood of the project. | A clear API, detailed guidelines, and a plugin registry make it trivial to add new features. |
| **Transparency** | Users should know exactly what the tool is doing to trust it. | Every change is logged with a human‑readable description and can be reverted at any time. |
| **Documentation‑first** | A project that is well‑documented grows faster and is easier to maintain. | The repository contains exhaustive docs, code comments, and a developer guide. |

---

## Project Layout Tree

```
FalloutNew-Cheats/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── docs/
│ ├── architecture.md
│ ├── api/
│ │ ├── core.md
│ │ └── plugins.md
│ ├── guides/
│ │ ├── installation.md
│ │ └── usage.md
│ └── faq.md
├── src/
│ ├── core/
│ │ ├── engine.py
│ │ ├── logger.py
│ │ └── config.py
│ ├── plugins/
│ │ ├── health/
│ │ │ └── health_plugin.py
│ │ ├── inventory/
│ │ │ └── inventory_plugin.py
│ │ └── ui/
│ │ └── ui_plugin.py
│ └── utils/
│ ├── serializer.py
│ └── validator.py
├── tests/
│ ├── test_core.py
│ ├── test_plugins.py
│ └── test_utils.py
└── requirements.txt
```

* **`docs/`** – All reference material.
* **`src/`** – The source code, split into core logic, plugin implementations, and shared utilities.
* **`tests/`** – Automated tests that run on every CI build.
* **`requirements.txt`** – Python dependencies (the framework is written in Python for maximum portability).

---

## How It Works

1. **Bootstrapping**
 When the game starts, the `engine.py` module is injected via a lightweight loader. It reads the user’s configuration file (`config.yaml`) and builds a runtime environment.

2. **Configuration**
 The YAML file contains a list of plugins to load, along with optional parameters for each. Example:

   ```yaml
 plugins:
     - name: health
       enabled: true
       max_hp: 200
     - name: inventory
       enabled: false
     - name: ui
       enabled: true
       theme: dark
   ```

3. **Plugin Lifecycle**
 Each plugin implements a standard interface (`PluginInterface`) with methods `initialize()`, `update()`, and `shutdown()`.
 * `initialize()` sets up state and registers callbacks.
 * `update()` is called every frame and performs the plugin’s logic.
 * `shutdown()` cleans up resources.

4. **Safety Layer**
 Before any plugin makes a change, the `validator.py` module checks that the target address is within a permitted range. If a plugin attempts to write outside that range, the action is blocked and logged.

5. **Logging & Reversion**
 Every modification is recorded in a log file (`cheats.log`). Users can review the log or revert changes by restoring from a snapshot created by the `serializer.py` module.

6. **User Interface**
 The `ui_plugin.py` provides an in‑game overlay that displays current plugin status, keybindings, and a quick‑access menu. The overlay is rendered using the game’s native UI system through a small wrapper.

---

## Extending the Project

### 1. Create a New Plugin

1. **Folder** – Add a new folder under `src/plugins/` with the plugin name.
2. **Implementation** – Create a file `your_plugin.py` that imports `PluginInterface` from `core`.
3. **Register** – Add your plugin to the `plugin_registry.py` so the engine can discover it.
4. **Configuration** – Update `docs/guides/installation.md` to show how users can enable the plugin.

### 2. Use the API

The public API is exposed via the `core.api` package. Functions include:

* `get_player_state()` – Retrieve current health, inventory, and stats.
* `set_player_state(state)` – Safely apply a new state.
* `register_event(event_name, callback)` – Hook into game events (e.g., `on_damage_taken`).

Refer to `docs/api/core.md` for full documentation.

### 3. Run Tests

```bash
$ python -m unittest discover tests
```

All tests must pass before submitting a pull request.

### 4. Contributing

* Follow the style guidelines in `CONTRIBUTING.md`.
* Use descriptive commit messages and keep commits focused.
* Include tests for any new functionality.

---

## Frequently Asked Questions

| Question | Answer |
|----------|--------|
| **How do I install the framework?** | Follow the instructions in `docs/guides/installation.md`. The installer copies the loader into the game’s `Data\Scripts` directory. |
| **Can I use the framework on a console?** | The current implementation relies on a Windows environment and Python. Porting to console platforms is non‑trivial and not supported at present. |
| **Will it break my save files?** | The safety checks and logging mechanisms protect against accidental corruption. However, it is always recommended to back up your saves before enabling new plugins. |
| **What if I encounter a crash?** | Check `cheats.log` for any failed operations. You can disable the offending plugin in the configuration file and restart the game. |
| **Can I share my custom plugins?** | Yes! Publish them on the repository’s *plugins* section or share a GitHub Gist. Community contributions are encouraged. |
| **Is the framework actively maintained?** | The core team releases updates quarterly. Community contributors keep the plugin ecosystem vibrant. |
| **Does it interfere with other mods?** | The framework is designed to coexist with other mods. If you experience conflicts, disable the framework temporarily and report the issue. |

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for details. The MIT License allows unrestricted use, modification, and redistribution, provided the original copyright notice and license text are retained.

---

*Thank you for exploring FalloutNew‑Cheats. Happy gaming!*