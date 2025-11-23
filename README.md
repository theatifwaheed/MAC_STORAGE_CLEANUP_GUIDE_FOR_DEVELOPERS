# Mac Storage Cleanup Guide

## ✅ Already Cleaned

### Flutter & Dart
- ✅ Flutter pub cache (`~/.pub-cache`) - **103MB freed**
- ✅ Flutter build directories in all projects
- ✅ `.dart_tool` directories
- ✅ Flutter plugins cache

### Android
- ✅ Gradle caches (`~/.gradle/caches`) - **2.4GB freed**
- ✅ Gradle daemon
- ✅ Android build directories
- ✅ AVD data reset (5 AVDs: Medium_Phone, Pixel_9_Pro_Fold, Pixel_9_Pro_XL, Resizable_Experimental, Small_Phone) - **1.9GB freed**

### iOS
- ✅ iOS Simulators data reset (all simulators)
- ✅ Xcode DerivedData
- ✅ Xcode Archives
- ✅ CocoaPods cache
- ✅ iOS Pods directories
- ✅ iOS build directories

### Projects Cleaned
- ✅ zikrio (Flutter)
- ✅ mtrade_flutter (Flutter)
- ✅ tadawuly-flutter (Flutter)
- ✅ bloc_app_create (Flutter)
- ✅ flutter_media_downloader (Flutter)
- ✅ fixtral (Node.js - removed node_modules, .next, etc.)

---

## 🧹 Additional Mac Storage Cleanup Recommendations

### 1. System Caches (Safe to Clean)
```bash
# User caches
rm -rf ~/Library/Caches/*

# System logs (older than 7 days)
sudo find /private/var/log -type f -mtime +7 -delete

# User logs
rm -rf ~/Library/Logs/*
```

### 2. Homebrew Cleanup (If you use Homebrew)
```bash
# Remove old versions and cache
brew cleanup --prune=all

# Remove old downloads
rm -rf ~/Library/Caches/Homebrew/downloads/*
```

### 3. Docker Cleanup (If you use Docker)
```bash
# Remove unused containers, networks, images, and build cache
docker system prune -a --volumes

# Remove all stopped containers
docker container prune

# Remove unused images
docker image prune -a
```

### 4. npm/yarn Global Cache (If you use Node.js globally)
```bash
# npm cache
npm cache clean --force

# yarn cache
yarn cache clean

# Remove global node_modules if not needed
# Check size first: du -sh ~/.npm ~/.yarn
```

### 5. Python Cache (If you use Python)
```bash
# pip cache
pip cache purge

# Python bytecode cache
find ~ -type d -name __pycache__ -exec rm -r {} + 2>/dev/null
find ~ -name "*.pyc" -delete 2>/dev/null
```

### 6. Xcode Additional Cleanup
```bash
# Old simulators (if you have many)
xcrun simctl delete unavailable

# Device support files (old iOS versions)
rm -rf ~/Library/Developer/Xcode/iOS\ DeviceSupport/*

# Old documentation
rm -rf ~/Library/Developer/Shared/Documentation/DocSets
```

### 7. Mail Downloads & Attachments
```bash
# Mail attachments cache
rm -rf ~/Library/Mail/V*/MailData/Envelope\ Index*
rm -rf ~/Library/Containers/com.apple.mail/Data/Library/Caches/*
```

### 8. Browser Caches
- **Safari**: Safari → Preferences → Advanced → Show Develop menu → Empty Caches
- **Chrome**: Settings → Privacy → Clear browsing data
- **Firefox**: Preferences → Privacy → Clear Data

### 9. Time Machine Local Snapshots
```bash
# List local snapshots
tmutil listlocalsnapshots /

# Delete local snapshots (if you have Time Machine backups)
sudo tmutil deletelocalsnapshots /
```

### 10. Trash & Downloads
- Empty Trash: Right-click Trash → Empty Trash
- Clean Downloads folder of old files

### 11. Large Files Finder
```bash
# Find large files (>100MB) in your home directory
find ~ -type f -size +100M -exec ls -lh {} \; 2>/dev/null | awk '{print $5, $9}' | sort -h

# Find large directories
du -h ~ | sort -h | tail -20
```

### 12. Application Caches (Manual Check)
Check these locations for large files:
- `~/Library/Caches/` - Application caches
- `~/Library/Application Support/` - Application data (be careful!)
- `~/Library/Containers/` - Sandboxed app data

### 13. System Storage Optimization
```bash
# Clear system cache (requires admin)
sudo purge

# Clear DNS cache
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

### 14. VS Code / Cursor Extensions & Cache
```bash
# VS Code extensions cache
rm -rf ~/.vscode/extensions/.obsolete

# Cursor cache (if applicable)
rm -rf ~/Library/Application\ Support/Cursor/Cache/*
rm -rf ~/Library/Application\ Support/Cursor/CachedData/*
```

### 15. Git Repositories
```bash
# Clean git repositories (removes untracked files and directories)
# Run in each project: git clean -fdx

# Remove old git objects
git gc --prune=now --aggressive
```

---

## 📊 Storage Analysis Commands

### Check Disk Usage
```bash
# Overall disk usage
df -h

# Home directory breakdown
du -sh ~/* | sort -h

# Find largest directories
du -h ~ | sort -h | tail -20
```

### Check Specific Cache Sizes
```bash
# Check common cache sizes
du -sh ~/.pub-cache ~/.gradle ~/.android ~/.npm ~/.yarn ~/Library/Caches 2>/dev/null
```

---

## ⚠️ Important Notes

1. **Backup First**: Before deleting anything important, make sure you have backups
2. **Test After Cleanup**: After cleaning caches, test your applications to ensure they work correctly
3. **Re-download**: Some caches will be recreated when you use the applications (this is normal)
4. **AVDs & Simulators**: The AVDs and Simulators have been reset but not deleted. They will recreate data on first use.

---

## 🎯 Quick Cleanup Script

Save this as `cleanup.sh` and run it periodically:

```bash
#!/bin/bash

echo "🧹 Starting Mac cleanup..."

# Flutter
flutter clean
flutter pub cache clean

# Gradle
rm -rf ~/.gradle/caches
rm -rf ~/.gradle/daemon

# Xcode
rm -rf ~/Library/Developer/Xcode/DerivedData
rm -rf ~/Library/Developer/Xcode/Archives

# CocoaPods
rm -rf ~/Library/Caches/CocoaPods

# Homebrew
brew cleanup --prune=all 2>/dev/null || true

# npm/yarn
npm cache clean --force 2>/dev/null || true
yarn cache clean 2>/dev/null || true

# Docker
docker system prune -a --volumes -f 2>/dev/null || true

# System
sudo purge 2>/dev/null || true

echo "✅ Cleanup complete!"
```

---

## 📈 Expected Storage Freed

Based on typical Mac setups:
- **Flutter/Dart**: 100-500MB
- **Gradle**: 2-5GB
- **Xcode DerivedData**: 5-20GB
- **Xcode Archives**: 1-10GB
- **Docker**: 5-50GB (if used)
- **Homebrew**: 1-5GB
- **npm/yarn**: 500MB-2GB
- **System Caches**: 1-5GB

**Total potential**: 15-100GB+ depending on usage

---

## 🔄 Maintenance Schedule

- **Weekly**: Clean Flutter/Gradle caches
- **Monthly**: Clean Xcode DerivedData, system caches
- **Quarterly**: Deep clean (Docker, Homebrew, large file audit)

