# Mignon-Pastel Icon Theme

Flat, pastel-colored icon theme for your Linux workspace.

## Installation
1. **Clone the repository**:

`git clone https://github.com/igorfmoraes/Mignon-icon-theme.git`

2. **Navigate to the cloned directory:**

`cd Mignon-icon-theme`

3. **Execute the installation script**

`./install.sh`

The script installs the theme to `~/.local/share/icons`.

**Installation Options**
Executing `./install.sh` without arguments installs only the base theme. Add the following flags to also install specific variants:

`-l`: Installs the Light version (excludes dark backgrounds).

`-d`: Installs the Dark version (excludes light backgrounds).

`-a`: Installs all theme versions. 

**Updating**
If the script is run from within a git clone, it prompts to check for updates before installing. It pulls the current branch from the repository, and skips the update if there are uncommitted local changes or if the repository is in a detached HEAD state. Downloading the repository as a compressed archive disables the script's update functionality.

## Compatibility
Tested on GNOME, KDE Plasma, Cinnamon, and COSMIC. The installation script detects the active desktop environment and builds a corresponding icon fallback list (`Inherits`), prioritizing, for example, Breeze on KDE Plasma, Mint-Y-Blue on Cinnamon, or Cosmic/Pop on COSMIC, defaulting to Adwaita otherwise. This means applications without a Mignon-specific icon still fall back to something visually consistent with the desktop environment.

## Alternative Installation Methods
The theme is also distributed through:

- openDesktop.org and its associated platforms (Pling, GNOME-Look, KDE-Look)
- Fedora COPR
- AUR (on hold: AUR account registration is currently closed)

These methods build the package on their own servers, so the desktop-environment-based fallback logic described above does not apply — only installation via the git-cloned script builds the `Inherits` list dynamically.

## Preview
**Base Theme**: The default version uses both white and dark bases for the icons.
![Mignon](preview.png)

**Light Version**: For light-themed desktop environments. Icon backgrounds are restricted to colors or black to maintain contrast.
![Mignon Light](preview-light.png)

**Dark Version**: For dark-themed desktop environments. Icon backgrounds are restricted to colors or white to maintain contrast.
![Mignon Dark](preview-dark.png)

## A Little More About Mignon Icons

The structural foundation of Mignon-Pastel is based on the [Tela-circle](https://github.com/vinceliuice/Tela-circle-icon-theme) icon theme by [vinceliuice](https://github.com/vinceliuice). The installation scripts and directory linkage logic are derived directly from that repository. Vince is a great designer and I love his themes.

I created it because finding the perfect pastel icon theme for my computer was a struggle, so here it is to fill this void.

## Contributing

I invite everyone to contribute by creating icons or sending suggestions/feedback for new application icons or structural modifications. A Figma file is included in the repository, providing the color palette, icon grid, and existing variants to standardize new additions.

Thanks to everyone who sees, uses and/or create issues in this project!
