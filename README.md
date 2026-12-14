<p align="center">
  <img src="Lunarion_Banner.png" width="100%" alt="Lunarion banner">
</p>

<h1 align="center">🌙 Lunarion</h1>

<p align="center"><b>A Luau UI library for Roblox.</b><br>One window. Every control. Made by Zeta.</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.0.0-808CFF?style=flat-square" alt="Version 3.0.0">
  <img src="https://img.shields.io/badge/Luau-00A2FF?style=flat-square&logo=lua&logoColor=white" alt="Luau">
  <img src="https://img.shields.io/badge/platform-Roblox-10111B?style=flat-square&logo=roblox&logoColor=white" alt="Roblox">
  <img src="https://img.shields.io/badge/themes-8-F48FB1?style=flat-square" alt="8 themes">
</p>

<p align="center">
  <a href="#-features">Features</a> ·
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-controls">Controls</a> ·
  <a href="#-themes">Themes</a> ·
  <a href="#-license">License</a>
</p>

---

## ✨ Features

| | |
|---|---|
| 🎛️ **Controls** | Buttons, dual buttons, toggles, sliders, dropdowns, inputs, keybinds, colorpickers, segmented, progress bars |
| 🗂️ **Layout** | Tabs, tab sections, sections, Homeboard, search, resize, minimise |
| 📝 **Text** | Labels, warning and approve labels, paragraphs |
| 🔑 **Key system** | Get Key button, saved keys, tutorial link |
| 💾 **System** | Notifications, config saving, local analytics |
| 🎨 **Style** | 8 built-in themes, custom themes, switchable icon sets |
| 🛡️ **Shield** | Client-side integrity layer (deters tampering, but no client is tamper-proof) |

---

## 📦 Load

```lua
local Lunarion = loadstring(game:HttpGet("YOUR_RAW_URL/Lunarion.lua"))()
```

## 🚀 Quick start

```lua
local verified = Lunarion:MakeKeySystem({
    Key = "YOUR-KEY",
    GetKeyLink = "https://your-link",
    SaveKey = true
})
if not verified then return end

local Window = Lunarion:MakeWindow({Name = "My Script"})
Window:MakeHomeboard({})

local Tab = Window:MakeTab({Name = "Main"})
Tab:AddSection({Name = "Combat"})

Lunarion:Init()
```

## 🧰 Controls

Click a control to see its code. Anything with a `Flag` is saved by default.

<details>
<summary><b>Button</b></summary>

```lua
Tab:AddButton({Name = "Teleport", Callback = function() end})
```

</details>

<details>
<summary><b>Toggle</b></summary>

```lua
Tab:AddToggle({Name = "Auto Farm", Default = false, Flag = "AutoFarm",
    Callback = function(value) end})
```

</details>

<details>
<summary><b>Slider</b></summary>

```lua
Tab:AddSlider({Name = "Walk Speed", Min = 16, Max = 100, Default = 16,
    Callback = function(value) end})
```

</details>

<details>
<summary><b>Dropdown</b></summary>

```lua
Tab:AddDropdown({Name = "Target", Options = {"Nearest", "Lowest HP"},
    Callback = function(value) end})
```

</details>

<details>
<summary><b>Input</b></summary>

```lua
Tab:AddInput({Name = "Nickname", Placeholder = "Type...",
    Callback = function(text) end})
```

</details>

<details>
<summary><b>Keybind</b></summary>

```lua
Tab:AddBind({Name = "Action", Default = Enum.KeyCode.F,
    Callback = function() end})
```

</details>

<details>
<summary><b>Colorpicker</b></summary>

```lua
Tab:AddColorpicker({Name = "ESP Color", Default = Color3.fromRGB(128, 140, 255),
    Callback = function(color) end})
```

</details>

<details>
<summary><b>Segmented</b></summary>

```lua
Tab:AddSegmented({Name = "Mode", Options = {"Easy", "Normal", "Hard"},
    Callback = function(value) end})
```

</details>

<details>
<summary><b>Progress bar</b></summary>

```lua
Tab:AddProgressBar({Name = "Loading", Value = 0.5})
```

</details>

<details>
<summary><b>Paragraph</b></summary>

```lua
Tab:AddParagraph("Welcome", "Built with Lunarion.")
```

</details>

## 🔔 Notifications

```lua
Lunarion:MakeNotification({Name = "Lunarion", Content = "Ready when you are"})
```

---

## 🎨 Themes

<p align="center">
  <img src="https://img.shields.io/badge/Lunarion-808CFF?style=for-the-badge" alt="Lunarion">
  <img src="https://img.shields.io/badge/Default-0963C3?style=for-the-badge" alt="Default">
  <img src="https://img.shields.io/badge/Amethyst-8B5CF6?style=for-the-badge" alt="Amethyst">
  <img src="https://img.shields.io/badge/Ocean-14B8A6?style=for-the-badge" alt="Ocean">
  <img src="https://img.shields.io/badge/Rose-F43F5E?style=for-the-badge" alt="Rose">
  <img src="https://img.shields.io/badge/Emerald-22C55E?style=for-the-badge" alt="Emerald">
  <img src="https://img.shields.io/badge/Light-2563EB?style=for-the-badge" alt="Light">
  <img src="https://img.shields.io/badge/Sakura-F48FB1?style=for-the-badge" alt="Sakura">
</p>

```lua
Lunarion:SetTheme("Ocean")
```

Add your own with `Lunarion:AddTheme(name, theme)`.

## 🧩 Icon credits

- [Lucide](https://lucide.dev) (ISC), via latte-soft/lucide-roblox
- [Solar](https://github.com/480-Design/Solar-Icon-Set) © 480 Design (CC BY 4.0)
- [Gravity UI](https://github.com/gravity-ui/icons) © YANDEX LLC (MIT)
- Loaded through Footagesus/Icons (MIT)

## 📄 License

See [LICENSE](LICENSE). Third-party icons keep their own licenses, listed above.

---

<p align="center">🌙 <b>Lunarion</b> · Made by Zeta</p>