# Screenshots

Apologies for the resolution/scale — captured in QEMU, so there are black bars.

## Installation

<p align="center">
  <img src="https://github.com/user-attachments/assets/12ba5f50-ffe9-4e95-bf1a-a741bf490f10" width="400">
  <img src="https://github.com/user-attachments/assets/4579c043-6133-4b7a-95ee-2e9cf994a8bc" width="400">
  <img src="https://github.com/user-attachments/assets/3918d9a7-f751-4a58-8fb4-82b9edc34d49" width="400">
</p>

## System

<p align="center">
  <img src="https://github.com/user-attachments/assets/2d94c8da-5184-4d23-a4e5-e86fd65594b6" width="400">
  <img src="https://github.com/user-attachments/assets/6ec62edb-18a2-4003-b461-b28903057c21" width="400">
  <img src="https://github.com/user-attachments/assets/6c11f201-77ea-4ed5-8a70-db3ee80da66f" width="400">
  <img src="https://github.com/user-attachments/assets/164de09c-f4c4-4b5b-bb0e-17964cd2d7f2" width="400">
</p>

## Games

<p align="center">
  <img src="https://github.com/user-attachments/assets/b3c0d83a-4fe0-4e6f-9200-f7bafe972d84" width="400">
  <img src="https://github.com/user-attachments/assets/ec83d912-5c37-453b-add6-6cb31f883d12" width="400">
  <img src="https://github.com/user-attachments/assets/760272b1-0a61-4501-b872-9e9be1999097" width="400">
  <img src="https://github.com/user-attachments/assets/5153f270-860f-4305-ac40-61114beabfbd" width="400">
  <img src="https://github.com/user-attachments/assets/edae8f0a-9d05-4625-9586-c1566f82a5e2" width="400">
  <img src="https://github.com/user-attachments/assets/78e4171a-598a-4454-97d8-79a396ab03fe" width="400">
  <img src="https://github.com/user-attachments/assets/d192227a-cb78-442e-8053-9e6c9037b5d9" width="400">
</p>

# KoruX Build

I am using `live-build` version **20250505** in a sid environment.

```
$ sudo apt-get update
$ sudo apt-get install -y live-build
$ sudo make build
```

Final file: `korux-live-0.01-amd64-xfce.iso`

# Login in live mode

* Login: `user`
* Password: `live`

# Description of the KoruX environment

- <strong>OS:</strong> ```KoruX```
- <strong>DE:</strong> ```Xfce4```
- <strong>DM:</strong> ```LightDM```
- <strong>WM:</strong> ```Xfwm4```
- <strong>Shell:</strong> ```Bash```
- <strong>Browser:</strong> ```Firefox```
- <strong>File Manager:</strong> ```Thunar```
- <strong>Terminal Emulator:</strong> ```xfce4-terminal```
- <strong>Bootloader:</strong> ```GRUB (grub-pc)```
- <strong>Init System:</strong> ```systemd```
- <strong>Based on:</strong> ```Debian 12 (Bookworm)```

# KoruX Installation

The KoruX operating system is installed using the Calamares installer. In live mode, there is an installer icon (shortcut) on the desktop:

<img width="340" height="200" src="https://github.com/user-attachments/assets/c56b0aa3-1344-401c-93d3-5c03da500b9b" />

# Testing the KoruX environment

After installing the KoruX system:
```
$ sudo run-korux-tests
```

Expected behavior:
```
All tests passed.
```

# Features of KoruX

* All essential packages are pre-installed via
  [pkgs.list.chroot](https://github.com/KoruX-GNU-Linux/KoruX/blob/master/config/package-lists/pkgs.list.chroot),
  including tools for development, system administration, multimedia,
  entertainment, desktop themes, networking, and system utilities. This ensures
  the system is ready for any task right out of the box.

* Latest Docker version is pre-installed for easy and secure container
  management.

* The default desktop environment features the custom `korux-theme`, set via
  `update-alternatives` for a distinctive look and feel. The PxPlus Cordata PPC-400
  font is included in the distribution and used by default, further enhancing the
  unique appearance.

* GRUB bootloader comes with a custom configuration, offering a visually
  recognizable and user-friendly startup experience. In some places, you might
  notice a cat — this is a reference to my pet, Flupi, who helped me develop this
  distribution.

<p align="center">
  <img src="https://github.com/user-attachments/assets/433aa424-d213-439d-b08a-99a6c6204d27" width="400">
  <img src="https://github.com/user-attachments/assets/b9bd85c3-0375-46e1-918f-8f89750a82aa" width="400">
</p>

* The default GRUB configuration includes custom kernel parameters for
  improved system behavior and debugging. The options `net.ifnames=0` and
  `biosdevname=0` ensure traditional network interface naming (like eth0) for
  consistency and easier management. `slub_debug=P`, `slab_nomerge`, and
  `page_poison=1` enable advanced memory debugging features, helping to detect and
  diagnose potential issues such as memory corruption or use-after-free bugs.
  Together, these parameters provide a more predictable environment and enhanced
  diagnostics, especially valuable for developers and advanced users.

* The `qa.service` starts at system boot and creates helpful files in the user’s
  home directory with recommendations for contributing to Debian’s development.

* The `clean-home` script provides an automated cleanup option during system
  shutdown or reboot. It removes temporary and history files—such as
  `.bash_history`, `.gdb_history`, and others—from both root and user directories.
  The script also secures the `.ssh` directory by setting proper permissions and
  clears the local package cache to free disk space. This helps maintain privacy,
  security, and system efficiency, giving users a clean workspace each session.

* The `pam_faillock` module is used in the PAM configuration to protect against
  brute-force attacks. User accounts are locked for 10 minutes after five failed
  login attempts, helping prevent unauthorized access. The setup includes
  pre-authentication checks, failure audits, and resets after successful
  authentication, adding an extra layer of security.

* A custom Firefox `user.js` configuration enhances privacy, security, and
  usability with a minimalist approach. Telemetry, crash reporting, Pocket,
  search suggestions, trending sites, and interface animations are disabled to
  reduce data sharing and distractions. HTTPS-only mode is enforced, form autofill
  is disabled, and selected data is cleared on shutdown for added privacy.
  Additional tweaks simplify the new tab page, URL bar, and toolbar, providing a
  cleaner and more focused browsing experience.

* The `~/.local/bin` directory includes scripts to simplify routine developer
  tasks, such as `apt-recent-installs.sh` for tracking package installations,
  `deb-clean.sh` for cleaning up package files, tools for creating archives, and
  other useful utilities.

* A highly minimalistic Xfce desktop setup with LightDM is provided, focused on
  efficiency and a clean workspace, with no desktop icons and extensive use of
  keyboard shortcuts for fast navigation. XFCE settings in `~/.config/xfce4` are
  tailored for streamlined terminal, keyboard, and window management, while
  numerous customizable terminal color schemes are available in
  `~/.local/share/xfce4/terminal/colorschemes`. This configuration delivers a
  clutter-free, keyboard-driven environment ideal for users who value speed and
  simplicity.

* The `sshd_config` is carefully hardened to prioritize security and minimize
  exposure to common attack vectors. It restricts insecure authentication methods
  and enforces best practices for remote access, integrating with the system’s
  authentication framework. This provides a secure default setup for users who
  value robust protection in their SSH environment.

* The OpenSSL configuration is set up for secure certificate management and
  communications, with an added section enabling support for GOST cryptographic
  algorithms. This expands the system’s compatibility to include Russian
  cryptographic standards, making it suitable for environments requiring GOST
  support alongside standard OpenSSL features.

* Pre-configured installation scripts for classic games like Diablo 1-2, Heroes 3,
  and the Quake series are available in `/opt/game-ports`. Users can easily install
  these games by running the provided `install.sh` script in each game’s directory,
  which handles secure downloading and setup automatically. This streamlines game
  installation and avoids the need for manual configuration.

* By default, popularity-contest is enabled (`PARTICIPATE="yes"` in
  `/etc/popularity-contest.conf`) — an anonymous collection of statistics about
  installed and used packages. It periodically sends aggregated data to the
  project’s server, helping improve prioritization of mirrors, packages, and
  dependencies. No personal data is collected; it can be disabled by editing
  the configuration or by removing the popularity-contest package.