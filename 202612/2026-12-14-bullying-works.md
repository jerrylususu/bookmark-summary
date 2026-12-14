# Bullying works
- URL: https://xeiaso.net/blog/2026/bullying-works/
- Added At: 2026-12-14 16:43:53
- Tags: #read #tips

## TL;DR
作者用 systemd slices 给 Chrome 和 VS Code 设置内存硬上限与 swap 上限，并限制 CPU，一旦超限就由 OOM killer 清理；这样可避免团本时 swap thrash 拖垮整机、被迫硬关机，通过 .desktop 包装脚本启动应用即可生效。

## Summary
这篇文章的作者 Xe Iaso 记录了一个很实际的 Linux 桌面痛点：打游戏（团本 raid）时，浏览器或编辑器把内存吃光，系统开始疯狂 swap thrash（交换抖动），所有进程卡死，只能硬关机；而他主板又记不住内存训练参数，重启很慢，结果因为 AFK 被踢出队伍。他一开始在 Bluesky/Mastodon 发帖求助（调侃 XKCD 386 效应：网上提问总会冒出个"其实你该……"的人），没得到答案，最后自己找到了答案——**systemd slices**。

**核心思路**：用内核 cgroup 给进程组设硬性资源上限，把"爆炸范围"限制在这组进程内部。进程一旦越界，内核的 OOM killer 就杀掉它，而不是拖垮整台机器导致 swap thrash。作者把这种做法戏称为"欺负（bullying）"Chrome 和 VS Code，逼它们守规矩。

**systemd slice 是什么**：它是 service（如 sshd）或 scope（systemd 托管的手动启动程序）的父对象，能设置几项约束——`MemoryMax`（内存硬上限）、`MemorySwapMax`（swap 上限）、`CPUQuota`（CPU 配额）、`AllowedCPUs`（绑定哪些 CPU 核）。作者顺带指出，在 KDE/GNOME 下每个应用其实已经被放进自己的 slice 里了（看 `/proc/self/cgroup` 就能看到 `app-*.scope`），只是默认没设限。

**具体做法分三步**：

1. 写 slice 定义文件，例如 `~/.config/systemd/user/app-vscodelimit.slice`，设 `MemoryHigh=14G`（软上限，超过后内核会回收/节流）、`MemoryMax=16G`（硬上限，超过触发 OOM kill）、`MemorySwapMax=0`（禁止换出，杜绝无限 swap thrash）、`CPUQuota=1200%`（最多相当于 12 个核的算力）、`AllowedCPUs`（绑核）。然后 `systemctl --user daemon-reload` 让 systemd 用户实例重新加载。

2. 写一个包装脚本（`~/.local/bin/launch-memory-limited`）：根据第一个参数的可执行文件路径判断是 Chrome 还是 VS Code，然后用 `systemd-run --user --scope --quiet --collect --slice="app-$slice.slice" --unit="app-$id-$$.scope" -- "$@"` 把应用进程塞进对应 slice 的 scope 里再启动。这里 `--scope` 让前台进程直接进入 cgroup，并保留当前 shell 的环境变量（对图形应用很重要）；`--collect` 在进程结束后自动清理 unit；`$$` 拼进 unit 名，避免重复启动时命名冲突。

3. 在 `~/.local/share/applications/` 下放对应的 `.desktop` 启动器，`Exec` 指向这个包装脚本（比如 `launch-memory-limited /usr/share/code/code %F`），然后把它拖到任务栏固定。这样从启动器点开的 Chrome/VS Code 才会受限；命令行直接启动则不受限。

**原理要点**：`MemoryHigh` 是软约束（超过会回收、节流），`MemoryMax` 才是硬约束，越界时 cgroup 级的 OOM killer 会杀掉超限进程组内的进程，而不是随机杀系统里的关键进程；`MemorySwapMax=0` 让进程想换页也不行，只能排队或被清理；`CPUQuota` 限制总量、`AllowedCPUs` 限制绑核，是两种不同维度的限制。

**隐含的注意点和坑**：文中的包装脚本只演示了 Chrome 和 VS Code 两条分支，Chrome 用的 `app-chromelimit.slice` 也需要同样建好；slice 名必须和脚本里 `--slice` 拼出来的名称精确一致；另外 `AllowedCPUs` 在 Linux 上 CPU 编号一般从 0 开始，作者写成 `1,2,3,...,12` 可能是笔误，实际应按主机的 CPU 列表来设。作者还自嘲这是"自作自受"（self-inflicted），以及 128Gi 内存值 CA$5000 的梗，整体行文风格轻松调侃，标题 "Bullying works"（霸凌/强迫是有效的）也是一语双关。
