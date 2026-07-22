# Remove unused simulators:
- https://gist.github.com/NicholasTD07/f4a0f50a89ffb14dece1

# Clear Developer Tools
- find `com.apple.DeveloperTools` in `/private/var/folders/`
- delete content

# Clear Xcode Cache
- find `com.apple.dt.Xcode`
- delete content

# Clear Simulator Dead Containers
- find `/Users/<UserName>/Library/Developer/CoreSimulator/Devices/`
- Check by size and open large folders
- find `data/Library/Caches/com.apple.containermanagerd/Dead`
- delete

# Clear Derived Data
- find `DerivedData` folder
- delete contant

# Find other unused files
Use [CleanMyMac X](https://cleanmymac.macpaw.com)
- use __System Junk__ to recognise problematic parts
- use __Space Lens__ to check folder structure