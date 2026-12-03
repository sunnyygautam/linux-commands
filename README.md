# 15 Linux Commands That Can Save Your Server

A quick-reference Linux troubleshooting runbook categorized by real-world production incidents: **performance degradation**, **disk exhaustion**, and **service crashes**.

---

## 1. Why Is My Server Slow? (CPU, Memory & I/O)

| # | Command | What It Checks & When to Use It |
| :--- | :--- | :--- |
| **01** | `uptime` | Displays system uptime, logged-in users, and **1, 5, and 15-minute load averages** to spot immediate CPU/I/O saturation. |
| **02** | `top` | Real-time interactive view of **CPU usage, memory consumption, and active processes** (press `P` to sort by CPU, `M` by memory). |
| **03** | `free -h` | Shows total, used, free, and **available RAM alongside swap usage** in human-readable units (`Gi`/`Mi`). |
| **04** | `vmstat 1` | Reports **virtual memory, paging, CPU context switches, and I/O wait (`wa`)** every 1 second to isolate resource bottlenecks. |
| **05** | `iostat -xz 1` | Monitors **extended disk I/O metrics and storage latency** (`%util`, `await`) every second, skipping idle devices (`-z`). |

---

## 2. Why Is My Disk Full? (Storage & File Descriptors)

| # | Command | What It Checks & When to Use It |
| :--- | :--- | :--- |
| **06** | `df -h` | Checks **available and used disk space** across all mounted filesystems and partitions. |
| **07** | `du -sh /var/*` | Summarizes directory sizes inside `/var` to quickly pinpoint bloated logs, caches, or container volumes. |
| **08** | `ncdu /` | Launches an **interactive terminal disk usage analyzer** to drill down into the largest folders fast. |
| **09** | `sudo lsof +L1` | Finds **deleted files still held open by running processes**—the classic culprit when `df` shows 100% full but `du` disagrees. |
| **10** | `lsblk` | Lists all **block storage devices, partitions, sizes, and mount points** in a clean tree layout. |

---

## 3. Why Did My Service Crash? (Logs, Kernel & Systemd)

| # | Command | What It Checks & When to Use It |
| :--- | :--- | :--- |
| **11** | `journalctl -u nginx -n 50` | Fetches the **last 50 systemd journal log lines** for a specific unit (replace `nginx` with your target service). |
| **12** | `sudo dmesg -T` | Reads the **kernel ring buffer with human-readable timestamps (`-T`)** to catch OOM-killer events, hardware faults, or driver errors. |
| **13** | `systemctl status nginx` | Displays **current service state, PID, memory footprint, exit codes**, and recent log snippets. |
| **14** | `systemctl --failed` | Lists every **systemd unit currently in a failed state** across the entire host. |
| **15** | `coredumpctl list` | Lists **recorded process crashes with available core dumps** for post-mortem debugging. |

---

## Related Runbooks
* [10 `curl` Commands to Debug APIs & Ingress](https://github.com/sunnyygautam/curl-debug)
* [Daily Git Workflows & Recovery Guide](https://github.com/sunnyygautam/git-commands)
