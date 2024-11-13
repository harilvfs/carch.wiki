# Carch Wiki

Welcome to the Carch wiki! Carch is a Bash-based Linux project aimed at automating and simplifying the setup process for Arch Linux users. It provides scripts for configuring various system components, such as window managers, package installations, theming, and more. The project features a modern, text-based user interface (TUI) using gum and figlet to create a visually appealing experience during setup.

![carchp1](https://github.com/harilvfs/carch/blob/main/preview/carchv3.0.gif)

---

## Contents

1. [Getting Started](#getting-started)
2. [Features](#features)
3. [Installation](#installation)
4. [Usage](#usage)
5. [Contributing](#contributing)
6. [FAQ](#faq)
7. [License](#license)

---

## Getting Started

Carch is designed to make setting up Arch Linux easier by automating common tasks. Before starting, ensure that you are using Arch Linux or an Arch-based distribution. Carch includes a variety of scripts to help you configure your system according to your preferences.

### Requirements

- Arch Linux or an Arch-based distribution
- Bash
- gum (for enhanced menu interaction)
- figlet (for stylized text headers)

---

## Features

#### Automated Arch Setup
- Simplifies the initial Arch Linux setup by providing scripts for installing essential packages, configuring window managers, and more.

#### Enhanced Text-Based User Interface
- Utilizes gum for a smoother, modern TUI experience and figlet for clear, stylized headers in menus.

#### Hyprland Setup Script
- Guides you through setting up and configuring Hyprland in a step-by-step manner.

#### Theming and Icon Setup
- Installs and configures themes and icons based on the user's environment (X11 or Wayland).

#### Package Installation
- Provides categorized scripts for different types of software (communication tools, browsers, editing software, etc.).

#### Extensible Design
- Users can easily add or modify scripts to customize their setup.

---

## Installation

To install Carch, run the following command in your terminal:

```bash
bash <(curl -L https://chalisehari.com.np/carch)
```

This command will download and execute the setup script, guiding you through the installation process.

---

## Usage

1. **Launch Carch by typing `carch` in your terminal:**
```bash
carch
```

2. **Main Menu Options:**
   - **Arch Setup:** Access a submenu with various setup options.
   - **Help:** Displays helpful information in a simple, easy-to-read format.
   - **Exit:** Exits the application.

3. **Arch Setup Submenu Options:**
   - **Install Essential Packages:** Installs the core packages required for your setup.
   - **Hyprland Setup:** Guides you through setting up Hyprland, with prompts and progress indicators.
   - **Theming and Icon Setup:** Installs and configures themes based on your display server environment.
   - **Communication Tools:** Installs essential communication applications.
   - **Browsers:** Provides options to install web browsers.
   - **Editing Software:** Installs various editing tools.
   - **Other Utilities:** Includes additional utility scripts.

4. **Navigating the TUI:**
   - Use the menu powered by gum for smooth navigation.
   - Select options with Enter, and follow on-screen instructions for further steps.

5. **Running Scripts Directly:**
   You can run specific scripts for tasks like package installation or theming directly from the TUI while keeping the main interface open.

---

## Contributing

Contributions are welcome! To contribute:

1. **Fork the repository** on GitHub.
2. **Create a new branch** for your feature or bug fix.
3. **Submit a pull request** once your changes are ready for review.

For bug reports or feature suggestions, please open an issue on the [GitHub repository](https://github.com/harilvfs/carch/issues).
For the contributing guide, [check out contributing.md](https://github.com/harilvfs/carch/blob/main/.github/CONTRIBUTING.md).

---

## FAQ

**Q: What is Carch?**  
A: Carch is a tool designed to simplify and automate the setup process for Arch Linux users. It provides scripts for various tasks, including installing packages and configuring the system.

**Q: Can I use Carch on non-Arch Linux distributions?**  
A: Carch is specifically designed for Arch Linux and Arch-based distributions. Using it on other distributions may cause unexpected behavior.

**Q: How do I customize the scripts?**  
A: You can edit the Bash scripts located in the Carch repository. The modular design allows for easy addition or modification of scripts to meet your specific setup requirements.

---

## License

Carch is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

---



