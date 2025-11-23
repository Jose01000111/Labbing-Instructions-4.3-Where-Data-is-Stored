## 🧪 Labbing Instructions: 4.3 Where Data is Stored (weight: 3)

---

>💬 **Tip:** Paste this study guide into ChatGPT and ask for **more instructions** by specifying:  
>- “Provide step-by-step lab instructions for this objective.”  
>- “Include which Linux distro to use (Debian/Ubuntu or RHEL/Fedora).”  
>- “Show examples of installing, verifying, and managing desktop and server applications.”  
>- “Include minimal command-line practice for package management and development tools.”  
>- “Focus only on what is most important for passing the LPI Linux Essentials exam.”  

>This will prompt ChatGPT to give **practical, exam-focused lab steps** for each section.

---

**Objective:** Explore where Linux stores programs, configurations, processes, memory info, system messages, and logs.

**Step-by-Step Lab Instructions:**

1. 💻 **Explore program and configuration directories**  
   - Command: `ls /bin /usr/bin /usr/local/bin`  
     - Observe: Common system executables, their locations.  
   - Command: `ls /etc/`  
     - Observe: Configuration files for services, networking, users.  
   - Command: `ls -a ~`  
     - Observe: Hidden files like `~/.bashrc`, `~/.profile` storing user configs.  
   - Tip: Try `cat` on small config files to see their contents (e.g., `cat /etc/hostname`).

2. ⚙️ **View running processes**  
   - Command: `ps aux`  
     - Observe: Process IDs (PID), CPU/memory usage, user owning the process.  
   - Command: `top`  
     - Observe: Real-time updates of resource usage, top-consuming processes.  
   - Tip: Press `q` to exit `top`.

3. 🧠 **Check memory usage**  
   - Command: `free -h`  
     - Observe: Total, used, free memory and swap usage.  
   - Command: `cat /proc/meminfo`  
     - Observe: Detailed breakdown including buffers, cached memory.  

4. 📣 **View system messages**  
   - Command: `dmesg | tail`  
     - Observe: Recent kernel messages, hardware detection, driver loads.  
   - Command: `journalctl -k | tail` (for systemd systems)  
     - Observe: Kernel logs for troubleshooting hardware or boot issues.  

5. 📝 **Explore system logs**  
   - Command: `ls /var/log/`  
     - Observe: Log files like `syslog`, `auth.log`, `kern.log`.  
   - Command: `cat /var/log/syslog | tail`  
     - Observe: Latest system events, warnings, errors.  
   - Command: `cat /var/log/auth.log | tail`  
     - Observe: Recent login attempts, authentication events.  
   - Tip: Older logs may be compressed (e.g., `syslog.1.gz`).

6. 🛠️ **Examine key virtual directories**  
   - Command: `ls /boot/`  
     - Observe: Kernel images (`vmlinuz`), initramfs, GRUB files.  
   - Command: `ls /proc/`  
     - Observe: Virtual process info; look for directories with PIDs.  
   - Command: `ls /dev/`  
     - Observe: Device files for storage, terminals, USBs.  
   - Command: `ls /sys/`  
     - Observe: Kernel and hardware info; explore subdirectories like `/sys/class/` or `/sys/block/`.

**Tips:**  
- Compare outputs before and after starting/stopping a process to see changes in `/proc/`.  
- Explore hidden config files in home directories for user-level settings.  
- `/proc` and `/sys` are virtual filesystems: they reflect system state but take no disk space.  
- Check swap usage; low swap may indicate RAM pressure.  
- Logs rotate regularly; check both current and older compressed logs.  
