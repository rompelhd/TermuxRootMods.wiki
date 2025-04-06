# TermuxRootMods Wiki

Welcome to the official **TermuxRootMods** documentation! This project provides advanced tools to enhance Termux functionality with root access.

TermuxRootMods is designed for power users who want to customize their Termux environment, add powerful features, and automate tasks on Android.

---

## 🚀 Installation

To install TermuxRootMods, follow these steps:

1. **Download the module** from the official repository.
2. **Install it with Magisk** using:
   ```sh
   magisk --install-module termuxrootmods.zip
   ```
3. **Reboot the device** to apply changes.

4. **Verify installation** by running:
   ```sh
   ls -l /system/etc/mkshrc
   ```

---

## 🛠 Usage

Once installed, you can use the following commands:

- `servistatus` → Displays active services status.
- `temps` → Monitors system temperature.
- `cleaner` → Cleans temporary files and improves performance.
- `fsu` → Executes advanced filesystem operations.

---

## ⚙️ Configuration

To customize TermuxRootMods:

Edit the configuration file located at:
```sh
/data/data/com.termux/files/root-home/.config/TermuxRootMods/.trm
```

Modify variables such as `SDCARD` and `ROOT_HOME` based on your needs.

You can also personalize aliases in:
```sh
/sdcard/.aliases
```

---

## ❓ Frequently Asked Questions (FAQ)

**Do I need root access to use TermuxRootMods?**  
Yes, some functionalities require root permissions to work properly.

**Do changes persist after reboot?**  
Yes, files in `/system/etc/` are mounted with Magisk and persist across reboots.

**How can I uninstall the module?**  
To remove TermuxRootMods, use:
```sh
magisk --remove-module termuxrootmods
```

---

## 🤝 Contributions

If you want to contribute to TermuxRootMods, you can:

- Report issues in **Issues**.
- Suggest improvements and submit **Pull Requests**.
- Document features in the **Wiki** to help new users.

---

## 📌 Resources

- [Official Repository](#)
- [TermuxRootMods Wiki](#)

