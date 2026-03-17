# 🔧 Environment Variable Manager

<div align="center">

[![GitHub stars](https://img.shields.io/github/stars/soladdev/tauri-boilerplate?style=social)](https://github.com/soladdev/tauri-boilerplate)
[![GitHub forks](https://img.shields.io/github/forks/soladdev/tauri-boilerplate?style=social)](https://github.com/soladdev/tauri-boilerplate/fork)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.2-orange.svg)](https://www.rust-lang.org/)
[![React](https://img.shields.io/badge/React-18.2-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue.svg)](https://www.typescriptlang.org/)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux-lightgrey.svg)]()

A cross-platform **Tauri + React + Rust** environment variable manager that helps developers easily manage user-level environment variables.

[Features](#features) • [Quick Start](#quick-start) • [Usage](#usage) • [Screenshots](#screenshots) • [Development](#development)

</div>

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
  - [View Environment Variables](#view-environment-variables)
  - [Add Environment Variables](#add-environment-variables)
  - [Edit Environment Variables](#edit-environment-variables)
  - [Delete Environment Variables](#delete-environment-variables)
  - [Search & Filter](#search--filter)
  - [Theme Toggle](#theme-toggle)
- [Project Structure](#project-structure)
- [Development](#development)
  - [Dev Mode](#dev-mode)
  - [Build](#build)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### 🎯 Core Features
- ✅ **View Environment Variables** - Display all user-level env vars in a table
- ➕ **Add Environment Variables** - Create new variables with real-time validation
- ✏️ **Edit Environment Variables** - Inline editing for quick value updates
- 🗑️ **Delete Environment Variables** - Safe deletion with confirmation
- 🔍 **Search & Filter** - Quick search by variable name or value
- 🎨 **Theme Toggle** - Light and dark mode support

### 🛡️ Validation
- ✅ **Variable Name Format** - Ensures proper naming conventions
- 📁 **Path Validation** - Auto-detects if path-type values exist
- 🔄 **Real-time Validation** - Instant feedback while typing
- ⚠️ **Status Indicators** - Clear validity status for each variable

### 🎨 User Experience
- 🌗 **Light/Dark Themes** - Easy on the eyes in any lighting
- 📱 **Responsive Design** - Adapts to different screen sizes
- 💾 **Auto-save** - Changes persist immediately to shell config files
- 📋 **One-click Copy** - Copy variable values to clipboard
- 🔄 **Live Refresh** - View the latest environment variable state

## 🏗️ Tech Stack

- **Frontend**: React 18 + TypeScript + Vite
- **Backend**: Rust + Tauri Framework
- **Styling**: CSS3 (light/dark theme support)
- **Communication**: Tauri API (invoke/commands)
- **Platform**: macOS, Linux
- **Storage**: Shell config files (~/.bashrc, ~/.zshrc)

## 🚀 Quick Start

### Prerequisites

Ensure you have the following installed:

- [Node.js](https://nodejs.org/) ≥ 18.0.0
- [Rust](https://rustup.rs/) ≥ 1.70.0
- [Tauri CLI](https://tauri.app/v1/guides/getting-started/prerequisites) (optional)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/soladdev/tauri-boilerplate.git
cd tauri-boilerplate
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development mode**
```bash
npm run tauri dev
```

This will start:
- Vite dev server (http://localhost:1420)
- Tauri desktop app

4. **Build for production**
```bash
npm run tauri build
```

## 📖 Usage

### View Environment Variables

On startup, the app loads and displays all user-level environment variables:
- 📊 Table layout
- 🏷️ Variable name column
- 💬 Value column (long text truncated)
- ✅ Status column shows validity
- ⚙️ Actions column with edit/delete buttons

### Add Environment Variables

1. Click the **"➕ Add Variable"** button
2. Enter variable name (e.g. `NODE_ENV`)
3. Enter variable value (e.g. `production`)
4. Check real-time validation:
   - ✅ Green = valid
   - ❌ Red = has issues
5. Click **"💾 Save"** to add

### Edit Environment Variables

1. Find the variable in the list
2. Click the **"✏️"** edit button
3. Modify the value in the value column
4. Click **"💾"** to save or **"❌"** to cancel

### Delete Environment Variables

1. Find the variable in the list
2. Click the **"🗑️"** delete button
3. Confirm in the dialog

⚠️ **Note**: Deleted variables are removed from your shell config file

### Search & Filter

Type in the search box to filter by variable name or value:
- Real-time search, no Enter needed
- Case-insensitive matching
- Filtered count shown at the bottom

### Theme Toggle

Click the **"🌙/☀️"** button in the top-right to switch themes:
- 🌙 Dark theme - for low-light environments
- ☀️ Light theme - for bright environments

Theme preference is remembered on next launch

## 🏛️ Project Structure

```
tauri-boilerplate/
├── src/                          # React frontend
│   ├── main.tsx                  # React entry
│   ├── App.tsx                   # Main app component
│   ├── App.css                   # App styles (light/dark theme)
│   └── index.css                 # Global styles
├── src-tauri/                    # Rust backend
│   ├── src/
│   │   └── main.rs               # Rust backend
│   │                               - get_env_vars()  Get env vars
│   │                               - add_env_var()   Add env var
│   │                               - update_env_var() Update env var
│   │                               - delete_env_var() Delete env var
│   │                               - validate_env_value() Validate
│   ├── Cargo.toml                # Rust dependencies
│   ├── tauri.conf.json           # Tauri config
│   │                               - Window: 1200x800
│   │                               - fs and os permissions enabled
│   └── build.rs                  # Build script
├── index.html                    # HTML entry
├── vite.config.ts                # Vite config
└── package.json                  # Frontend dependencies
    └── Dependencies:
        ├── react ^18.2.0
        ├── @tauri-apps/api ^1.5.0
        ├── @tauri-apps/cli ^1.5.0
        └── vite ^4.4.5
```

## 💻 Development

### Dev Mode

```bash
# Start dev server and desktop app
npm run tauri dev

# Frontend only (browser preview)
npm run dev
```

Dev mode features:
- 🔥 Hot reload (frontend changes apply instantly)
- 🔄 Live rebuild (Rust changes auto-recompile)

### Build

```bash
# Build for production
npm run tauri build
```

Build outputs:
- macOS: `.dmg` installer
- Linux: `.deb` or `.AppImage`

## 🔧 Rust API Reference

### Commands

#### `get_env_vars()`
Get all user-level environment variables

**Returns**: `Result<Vec<EnvVar>, String>`
```rust
struct EnvVar {
    key: String,
    value: String,
    is_valid: bool,
    error_message: Option<String>,
}
```

#### `add_env_var(key: String, value: String)`
Add a new environment variable

**Parameters**:
- `key`: Variable name
- `value`: Variable value

**Returns**: `Result<(), String>`

**Validation rules**:
- Key cannot be empty
- Must start with letter or underscore
- Only letters, numbers, and underscores allowed
- Cannot duplicate existing variables

#### `update_env_var(key: String, value: String)`
Update an existing environment variable

**Parameters**:
- `key`: Variable name
- `value`: New value

**Returns**: `Result<(), String>`

#### `delete_env_var(key: String)`
Delete an environment variable

**Parameters**:
- `key`: Variable name to delete

**Returns**: `Result<(), String>`

#### `validate_env_value(key: &str, value: &str)`
Validate environment variable value

**Parameters**:
- `key`: Variable name
- `value`: Variable value

**Returns**: `Result<(bool, Option<String>), String>`
- `(true, None)`: Validation passed
- `(false, Some(msg))`: Validation failed, returns error message

## 🐛 Troubleshooting

### Build fails with "cannot find command tauri"

**Solution**:
```bash
npm install
# Or install Tauri CLI globally
npm install -g @tauri-apps/cli
```

### Permission error when modifying shell config

**Cause**: Write permissions required for `~/.bashrc` or `~/.zshrc`

**Solution**:
1. Ensure you have write access to the file
2. Check if the file exists
3. Create the config file manually if missing

### Environment variable changes don't take effect

**Cause**: Current session doesn't auto-update

**Solution**:
```bash
# Reload shell config
source ~/.bashrc
# or
source ~/.zshrc
```

### Path validation too strict

**Note**: Values containing `/` or `\` are checked for path existence

**Workaround**: Use relative paths or avoid `/` if not an actual path

## 🤝 Contributing

Issues and Pull Requests are welcome!

### Workflow

1. Fork [this repository](https://github.com/soladdev/tauri-boilerplate)
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source under the MIT License - see [LICENSE](LICENSE) for details.

## 📸 Screenshots

### Light Theme
```
┌──────────────────────────────────────────────────────────┐
│ 🔧 Environment Variable Manager   [🌙] [🔄] [➕ Add]      │
├──────────────────────────────────────────────────────────┤
│ 🔍 Search environment variables...                       │
├──────────────────────────────────────────────────────────┤
│ Name        │ Value                 │ Status  │ Actions  │
├──────────────────────────────────────────────────────────┤
│ NODE_ENV    │ development           │ ✅ Valid │ ✏️ 🗑️   │
│ PATH        │ /usr/local/bin:...    │ ✅ Valid │ ✏️ 🗑️   │
│ JAVA_HOME   │ /opt/java             │ ❌ Invalid│ ✏️ 🗑️   │
└──────────────────────────────────────────────────────────┘
3 env vars total | Showing 3
💡 Changes are saved to your shell config file
```

### Dark Theme
[Switch to dark color scheme]

## 🙏 Acknowledgments

- [Tauri Team](https://tauri.app/) - Cross-platform app framework
- [React Team](https://reactjs.org/) - Frontend UI library
- [Rust Team](https://www.rust-lang.org/) - Systems programming language

---

<div align="center">

**⭐ If this project helps you, please give it a star!**

[⬆ Back to top](#environment-variable-manager)

</div>
