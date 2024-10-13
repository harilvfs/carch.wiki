# Carch Wiki

Welcome to the Carch wiki! Carch is a Bash-based Linux project aimed at automating and simplifying the setup process for Arch Linux users. It provides scripts for configuring various system components, such as window managers, package installations, theming, and more. The project features a text-based user interface (TUI) to enhance the user experience during the setup process.

---

## Contents

1. [Getting Started](#getting-started)
2. [Features](#features)
3. [Installation](#installation)
    - [AUR Installation](#aur-installation)
    - [GitHub Installation](#github-installation)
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
- `whiptail` (for dialog-based interfaces)

---

## Features

- **Automated Arch Setup:** Simplifies the initial Arch Linux setup by providing scripts for installing essential packages, configuring window managers, and more.
- **Text-Based User Interface (TUI):** Uses `whiptail` for a simple, interactive setup process.
- **Hyprland Setup Script:** Guides you through setting up and configuring Hyprland in a step-by-step manner.
- **Theming and Icon Setup:** Installs and configures themes and icons based on the user's environment (X11 or Wayland).
- **Package Installation:** Provides categorized scripts for different types of software (communication tools, browsers, editing software, etc.).
- **AUR Support:** Includes scripts for setting up AUR helpers like `Paru` and `Yay`.
- **Extensible Design:** Users can easily add or modify scripts to customize their setup.

---

## Installation

### AUR Installation

You can install Carch directly from the Arch User Repository (AUR):

1. **Using an AUR helper like `yay` or `paru`:**
   <pre><code>yay -S carch</code></pre>

2. **Manual AUR installation:**
   <pre><code>
   git clone https://aur.archlinux.org/carch.git
   cd carch
   makepkg -si
   </code></pre>

### GitHub Installation

To install Carch from the GitHub repository:

1. **Clone the repository:**
   <pre><code>
   git clone https://github.com/harilvfs/carch.git
   cd carch
   </code></pre>

2. **Install dependencies:**
   Ensure that `whiptail` and other required dependencies are installed.

3. **Make the main script executable:**
   <pre><code>chmod +x setup.sh</code></pre>

4. **Run Carch:**
   <pre><code>./setup.sh</code></pre>

5. **Optional: Build the binary using `shc`:**
   You can create a binary from the script:
   <pre><code>
   shc -f setup.sh -o carch
   mv carch ~/Documents/github/carch/build
   </code></pre>

---

## Usage

1. **Launch Carch:**
   <pre><code>./carch</code></pre>

2. **Main Menu Options:**
   - **Arch Setup:** Installs essential packages and configurations.
   - **Hyprland Setup:** Guides you through setting up Hyprland, with prompts and progress indicators.
   - **Theme and Icon Setup:** Installs and configures themes based on your display server environment.
   - **Help & Information:** Displays helpful information in a simple, easy-to-read format.
   - **Exit:** Exits the application.

3. **Navigating the TUI:**
   - Use arrow keys to navigate.
   - Press Enter to select an option.
   - Follow on-screen instructions for further steps.

4. **Running Scripts Directly:**
   You can run specific scripts for tasks like package installation or theming directly from the TUI while keeping the main interface open.

---

## Contributing

Contributions are welcome! To contribute:

1. **Fork the repository** on GitHub.
2. **Create a new branch** for your feature or bug fix.
3. **Submit a pull request** once your changes are ready for review.

For bug reports or feature suggestions, please open an issue on the [GitHub repository](https://github.com/harilvfs/carch/issues).
For Constributing guide [Check out constributing.md](https://github.com/harilvfs/carch/blob/main/.github/CONTRIBUTING.md)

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
