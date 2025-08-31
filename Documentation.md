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

Animated language cycling showcasing internationalization
Single-click installation start

## 2. Language Selection

70+ languages supported
Flag emojis for visual identification
Search functionality for quick selection
Generates /tmp/installer_config/language.sh for system configuration

## 3. Timezone Configuration

Interactive world map using Leaflet/OpenStreetMap
Click-to-select major cities
Expandable continent groups
Search by city or region
Creates /tmp/installer_config/setup_timezone.sh

## 4. Keyboard Layout

Layouts grouped by language/region
Live preview with test area
Support for special layouts (Dvorak, Colemak)
Generates /tmp/installer_config/setup_keyboard.sh

## 5. Installation Template Selection

Three installation modes:
* Install on Free Space

Automatically detects free space >10GB
Creates boot and root partitions automatically
Preserves existing data

* Erase Disk and Install

Complete disk wipe
Automatic partitioning based on boot mode (UEFI/Legacy)
Simplest installation method

* Manual Partitioning

Full control over partition layout
Create, delete, format, and resize partitions
Set custom mountpoints and boot flags
Advanced mode with GParted integration

## 6. Disk Utility (Manual Mode)

Features:

* Visual partition layout with size indicators
* Free space detection and utilization
* Multi-filesystem support: ext4, btrfs, NTFS, FAT32, exFAT, swap
* Automatic fstab generation
* Boot flag management
* Refresh and advanced editing via GParted

## 7. User Account Creation

User account setup with validation
Password strength indicator with requirements
Computer hostname configuration
Optional root account activation
Generates /tmp/installer_config/add_users.sh

## 8. Installation Progress

Real-time progress tracking
Detailed terminal output (collapsible)
Step-by-step status updates
Elapsed time display
Cancellation support with confirmation

Installation steps executed:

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

Success confirmation with animations
One-click system reboot

linexin-installer/
├── installer                      # Main application entry
├── welcome_widget.py         # Welcome screen
├── language_widget.py        # Language selection
├── timezone_widget.py        # Timezone with map
├── keyboard_layout_widget.py # Keyboard configuration
├── installation_template_widget.py # Template selection
├── disk_utility_widget.py    # Partition manager
├── user_creation_widget.py   # User setup
├── installation_widget.py    # Progress tracking
├── finish_widget.py          # Completion screen
│
├── bootloader.sh             # Bootloader installation
├── post-install.sh           # Post-install cleanup
├── remove_gpu.sh             # GPU driver management
├── remove_ucode.sh           # CPU microcode cleanup
├── translations/                  # Language files
└── simple_localization_manager.py # Translation engine