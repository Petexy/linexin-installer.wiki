# Overview
The Linexin Installer is a modern, user-friendly graphical installation tool for Linexin, an Arch Linux-based distribution. It can be modified to support other distributions. Built with GTK4 and libadwaita, it provides a streamlined installation experience with features including:

* Multi-language support with live UI translation
* Interactive timezone selection with world map
* Intelligent disk partitioning with automatic and manual modes
* Flexible installation templates (alongside existing OS, clean install, manual)
* Modern UI with smooth animations and responsive design
* Real-time installation progress with detailed logging


# System Requirements

**Minimum Requirements:**
* RAM: 2GB (4GB recommended)
* Storage: 15GB minimum free space
* Display: 1024x768 resolution
* Boot Mode: UEFI or Legacy BIOS supported
* Architecture: x86_64

**Software Dependencies:**
* Python 3.8+
* GTK 4.0+
* libadwaita 1.0+
* WebKit2GTK 6.0
* Standard Linux utilities: parted, mkfs, rsync, arch-chroot

# Installation Process
Step-by-Step Default Workflow

## 1. Welcome Screen

* Animated language cycling showcasing internationalization
* Single-click installation start

## 2. Language Selection

* Flag emojis for visual identification
* Search functionality for quick selection
* Generates /tmp/installer_config/language.sh for system configuration

## 3. Timezone Configuration

* Interactive world map using Leaflet/OpenStreetMap
* Click-to-select major cities
* Expandable continent groups
* Search by city or region
* Creates /tmp/installer_config/setup_timezone.sh

## 4. Keyboard Layout

* Layouts grouped by language/region
* Live preview with test area
* Support for special layouts (Dvorak, Colemak)
* Generates /tmp/installer_config/setup_keyboard.sh

## 5. Installation Template Selection

**Three installation modes:**
* Install on Free Space

> Automatically detects free space >10GB
> Creates boot and root partitions automatically
> Preserves existing data

* Erase Disk and Install

> Complete disk wipe
> Automatic partitioning based on boot mode (UEFI/Legacy)
> Simplest installation method

* Manual Partitioning

> Full control over partition layout
> Create, delete, format, and resize partitions
> Set custom mountpoints and boot flags
> Advanced mode with GParted integration

## 6. Disk Utility (Manual Mode)

Features:

* Visual partition layout with size indicators
* Free space detection and utilization
* Multi-filesystem support: ext4, btrfs, NTFS, FAT32, exFAT, swap
* Automatic fstab generation
* Boot flag management
* Refresh and advanced editing via GParted

## 7. User Account Creation

* User account setup with validation
* Password strength indicator with requirements
* Computer hostname configuration
* Optional root account activation
* Generates /tmp/installer_config/add_users.sh

## 8. Installation Progress

* Real-time progress tracking
* Detailed terminal output (collapsible)
* Step-by-step status updates
* Elapsed time display
* Cancellation support with confirmation

**Installation steps executed:**

1. Create installation directories
2. Mount rootfs image
3. Mount target partitions
4. Copy system files via rsync
5. Apply configuration scripts
6. Install bootloader (GRUB/systemd-boot/rEFInd)
7. Configure timezone, language, keyboard
8. Create user accounts
9. Clean up and unmount

## 9. Completion Screen

* Success confirmation with animations
* One-click system reboot

# Architecture

## Directory Structure

linexin-installer/<br>
├── installer                      # Main application entry<br>
├── welcome_widget.py         # Welcome screen<br>
├── language_widget.py        # Language selection<br>
├── timezone_widget.py        # Timezone with map<br>
├── keyboard_layout_widget.py # Keyboard configuration<br>
├── installation_template_widget.py # Template selection<br>
├── disk_utility_widget.py    # Partition manager<br>
├── user_creation_widget.py   # User setup<br>
├── installation_widget.py    # Progress tracking<br>
├── finish_widget.py          # Completion screen<br>
├── bootloader.sh             # Bootloader installation<br>
├── post-install.sh           # Post-install cleanup<br>
├── remove_gpu.sh             # GPU driver management<br>
├── remove_ucode.sh           # CPU microcode cleanup<br>
├── translations/                  # Language files<br>
└── simple_localization_manager.py # Translation engine<br>

## Configuration Storage
All installer configurations are stored in /tmp/installer_config/:

* etc/fstab - Generated filesystem table
* etc/timezone - Selected timezone
* etc/vconsole.conf - Console keyboard configuration
* etc/X11/xorg.conf.d/00-keyboard.conf - X11 keyboard layout
* language.sh - Language configuration script
* setup_timezone.sh - Timezone setup script
* setup_keyboard.sh - Keyboard setup script
* add_users.sh - User creation script
* .disk_utility_config.json - Partition configuration

# Localization System

## SimpleLocalizationManager
Features:
* Runtime language switching
* Automatic widget translation
* Message dialog patching
* Markup preservation

## Adding New Languages

1. Create translation module in translations/ directory
2. Add language code to supported_languages list
3. Translations auto-load on startup

**Translation Format:**<br>
> #translations/es_ES.py<br>
> translations = {<br>
>     "Welcome to": "Bienvenido a",<br>
>     "Begin Installation": "Iniciar instalación",<br>
>     # ... more translations<br>
> }<br>

## Adding Text To Existing Language
1. Open your desired language module in translations/ directory (e.g. en_US.py)
2. Add any text you want to be translated to other languages between the brackets
3. The installer will automatically translate text from a widget for selected language