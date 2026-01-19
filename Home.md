# Overview
The Linexin Installer is a modern, user-friendly graphical installation tool for Linexin, an Arch Linux-based distribution. It can be modified to support other distributions. Built with GTK4 and libadwaita, it provides a streamlined installation experience with features including:

- ✨ **Multi-language Support** - Live UI translation
- 🗺️ **Interactive Timezone Selection** - World map with city selection
- 💾 **Intelligent Disk Partitioning** - Automatic and manual modes
- 🚀 **Flexible Installation Templates** - Multiple installation scenarios
- 📊 **Real-time Progress Tracking** - Detailed logging and status updates
- 🎨 **Modern UI Design** - Smooth animations and responsive layout
- 🔧 **Extensible Architecture** - Easy to add custom widgets


# System Requirements

**Minimum Requirements:**
* RAM: 2GB (4GB recommended)
* Display: 1152×864 resolution
* Boot Mode: UEFI or Legacy BIOS supported
* Architecture: x86_64

**Software Dependencies:**
* GObject
* Python 3.8+
* GTK 4.0+
* libadwaita 1.0+
* WebKit2GTK 6.0
* GNOME Disks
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

**Warning! This widget imports methods from Disk Utility widget. If Disk Utility widget has been replaced, it may not work properly!**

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
2. Mount rootfs image using fstab generated previously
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
<br
/tmp/installer_config/ <br>
├── etc/<br>
│   ├── fstab                          # Filesystem table<br>
│   ├── timezone                       # Selected timezone<br>
│   ├── vconsole.conf                  # Console keyboard<br>
│   └── X11/xorg.conf.d/<br>
│       └── 00-keyboard.conf            # X11 keyboard<br>
├── language.sh                        # Language setup<br>
├── setup_timezone.sh                  # Timezone setup<br>
├── setup_keyboard.sh                  # Keyboard setup<br>
├── add_users.sh                       # User creation<br>
└── .disk_utility_config.json          # Partition config<br>

# Component Documentation

## DiskUtilityWidget

Key methods for partition management:
### Auto-configuration
> _auto_configure_disk()          # Smart partitioning<br>
> _detect_boot_mode()             # UEFI/Legacy detection<br>

### Manual operations
> _execute_create_partition(size, filesystem)<br>
> _execute_remove_partition()<br>
> _execute_format(filesystem)<br>
> _execute_set_mountpoint(mountpoint)<br>
> _execute_set_bootflag(enable)<br>

### Configuration
> _generate_fstab()               # Create /etc/fstab<br>
> _save_partition_config()        # Save configuration<br>

## InstallationWidget

Installation step configuration:
```python
InstallationStep(
     label="Step name",
     command=["command", "args"],
     description="User-friendly description",
     weight=1.0,      # Progress calculation weight
     critical=True    # Stop on failure if True 
)
```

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
```python
#translations/es_ES.py
translations = {
    "Welcome to": "Bienvenido a",
    "Begin Installation": "Iniciar instalación",
    # ... more translations
}
```

## Adding Text To Existing Language
1. Open your desired language module in translations/ directory (e.g. en_US.py)
2. Add any text you want to be translated to other languages between the brackets
3. The installer will automatically translate text from a widget for selected language

# Configuration Scripts

## bootloader.sh

**Intelligent bootloader selection based on system configuration:** <br>
Decision Logic:

* Detects boot mode (UEFI/Legacy)
* Scans for other operating systems
* Selects appropriate bootloader:

* systemd-boot: Single OS, UEFI mode
* rEFInd: Multi-boot UEFI systems
* GRUB: Legacy systems or user preference



### OS Detection Methods:

* Partition scanning with filesystem detection
* ESP bootloader discovery
* EFI boot entries analysis
* os-prober integration

## post-install.sh
**Post-installation cleanup tasks:**

* Remove live user account
* Clean temporary configurations
* Enable system services (GDM, Bluetooth)
* Initialize pacman keys
* Update system packages (if internet available)

## remove_gpu.sh
**Searches for the correct GPU present on the PC:**
* If it's NVIDIA older than Turing or AMD, it removes nvidia-open present in the Linexin by default
* If nvidia-open is not present by default in your distribution, you need to modify this script

## remove_ucode.sh
**Removes unnecessary microcode for the processor:**
* If AMD is found, it removes Intel microcode
* If Intel is found, it removes AMD microcode
* The script has been taken from Manjaro's setup directly and has not been modified

# Custom Widget Development

## Creating a Custom Installation Step
**1. Create Your Widget Class**

Create a new file custom_widget.py:

```python
#!/usr/bin/env python3
import gi
gi.require_version("Gtk", "4.0")
gi.require_version("Adw", "1")
from gi.repository import Gtk, Adw, GObject
from simple_localization_manager import get_localization_manager

class CustomWidget(Gtk.Box):
    # Define custom signals
    __gsignals__ = {
        'custom-action': (GObject.SignalFlags.RUN_FIRST, None, (str,))
    }
    
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.set_orientation(Gtk.Orientation.VERTICAL)
        self.set_spacing(20)
        self.set_margin_top(30)
        self.set_margin_bottom(30)
        
        # Register for localization
        get_localization_manager().register_widget(self)
        
        # Title
        self.title = Gtk.Label()
        self.title.set_markup('<span size="xx-large" weight="bold">Custom Step Title</span>')
        self.title.set_halign(Gtk.Align.CENTER)
        self.append(self.title)
        
        # Content area
        clamp = Adw.Clamp(margin_start=12, margin_end=12, maximum_size=600)
        clamp.set_vexpand(True)
        self.append(clamp)
        
        content_box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=10)
        clamp.set_child(content_box)
        
        # Add your custom UI elements here
        self.custom_entry = Gtk.Entry()
        self.custom_entry.set_placeholder_text("Enter custom value...")
        content_box.append(self.custom_entry)
        
        # Navigation buttons
        button_box = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=12)
        button_box.set_halign(Gtk.Align.CENTER)
        self.append(button_box)
        
        self.btn_back = Gtk.Button(label="Back")
        self.btn_back.add_css_class('buttons_all')
        button_box.append(self.btn_back)
        
        self.btn_proceed = Gtk.Button(label="Continue")
        self.btn_proceed.add_css_class('suggested-action')
        self.btn_proceed.add_css_class('buttons_all')
        self.btn_proceed.connect("clicked", self.on_continue_clicked)
        button_box.append(self.btn_proceed)
    
    def on_continue_clicked(self, button):
        # Validate input
        if not self.validate_input():
            return
        
        # Save configuration
        self.save_configuration()
        
        # Emit signal to proceed
        self.emit('custom-action', self.custom_entry.get_text())
    
    def validate_input(self):
        # Add your validation logic
        text = self.custom_entry.get_text()
        return len(text) > 0
    
    def save_configuration(self):
        # Save to /tmp/installer_config/
        import os
        config_dir = "/tmp/installer_config"
        os.makedirs(config_dir, exist_ok=True)
        
        with open(f"{config_dir}/custom_config.txt", "w") as f:
            f.write(self.custom_entry.get_text())
```

**2. Register Widget in installer.py**

Edit installer file:

```python
# Import your widget
from custom_widget import CustomWidget

# In MainWindow.__init__:
# Initialize widget
self.custom_page = CustomWidget()

# Add to stack
self.main_stack.add_named(self.custom_page, "custom")

# Connect navigation
self.custom_page.btn_back.connect("clicked", self.on_back_to_previous_from_custom)
self.custom_page.btn_proceed.connect("clicked", self.on_custom_continue)
self.custom_page.connect("custom-action", self.on_custom_action)


# Add navigation methods
def on_custom_continue(self, button):
    # Navigate to next page
    self.main_stack.set_visible_child_name("desired_page") #desired_page should be the page you want to go to after pressing Continue

# Add navigation methods
def on_back_to_previous_from_custom(self, button):
    # Navigate to previous page
    self.main_stack.set_visible_child_name("desired_page") #desired_page should be the page you want to go to after pressing Back


def on_custom_action(self, widget, data):
    print(f"Custom action received: {data}")
```

**3. Add to Navigation Flow in installer.py**

Update navigation in the desired location:
```python
# Example: Insert between timezone and keyboard
def on_timezone_selected(self, button):
    self.main_stack.set_visible_child_name("custom")  # Your custom widget
```

**4. Register potential script created by the custom widget in installer_widget.py**

```python
        steps.append(InstallationStep(
            label="Performing custom action",   #label can be changed to display what the installer is doing
            command=["sudo", "echo", "This is a custom command"],   #command can be changed to perform custom command
            description="Setting up temporary installation directories",    #description can be changed to display different sub-label in the installation process
            weight=0.5,     #weight decides how many percentage points should it weight during installation
            critical=True      #critical decides if the installation should be stopped when the command returned error
        ))
```

**5. Add Localization Support**

Create translations in translations/en_US.py and other languages, e.g.:

```python
translations = {
    "Custom Step Title": "Custom Step Title",
    "Enter custom value...": "Enter custom value...",
    # Add more translations
}
```