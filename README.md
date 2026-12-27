# MTProxyMax Fixed

Здесь версия MTProxyMax с исправлениями перезагрузки конфигурации. Изменения по сравнению с исходной версией записаны ниже.

`#mtproxy` `#конфигурация` `#shell`

This is a customized and optimized version of MTProxyMax with several critical fixes for production use.

## Key Fixes & Improvements:
- **Zero-Downtime Hot-Reload**: Replaced `SIGUSR1` with `SIGHUP` for the `telemt` engine, allowing instant configuration reloads without dropping existing user connections.
- **Docker Mount Fix**: Changed configuration saving logic to use `cat > config.toml` instead of `mv`, preserving the file's inode and ensuring Docker picks up changes immediately.
- **System Optimizations**: Integrated BBR, increased `ulimit` to 1,048,576, and tuned the network stack for high-load proxying.

## Installation
You can use this script to deploy or update your proxy nodes:
```bash
curl -L https://raw.githubusercontent.com/$(gh api user -q .login)/mtproxymax-fixed/main/mtproxymax -o /usr/local/bin/mtproxymax
chmod +x /usr/local/bin/mtproxymax
mtproxymax start
```
