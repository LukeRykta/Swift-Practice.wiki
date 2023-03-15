# Assets

PeertoPeer connection resource
https://developer.apple.com/documentation/multipeerconnectivity 

List of languages for correct syntax highlights for code snippets:
https://github.com/github/linguist/blob/master/lib/linguist/languages.yml

THE NUCLEAR OPTION: 
If you need to uninstall XCode for any reason. 
You will need to create a Shell script that deletes all related files Xcode. 

Contents of killxcode.sh

    killall Xcode
    xcrun -k
    xcodebuild -alltargets clean
    sudo rm -rf "$(getconf DARWIN_USER_CACHE_DIR)/org.llvm.clang/ModuleCache"
    sudo rm -rf "$(getconf DARWIN_USER_CACHE_DIR)/org.llvm.clang.$(whoami)/ModuleCa$
    sudo rm -rf /Applications/Xcode.app
    sudo rm -rf ~/Library/Caches/com.apple.dt.Xcode
    sudo rm -rf ~/Library/Developer
    sudo rm -rf ~/Library/MobileDevice
    sudo rm -rf ~/Library/Preferences/com.apple.dt.Xcode.plist
    sudo rm -rf ~/Library/Preferences/com.apple.dt.xcodebuild.plist
    sudo rm -rf /Library/Preferences/com.apple.dt.Xcode.plist
    sudo rm -rf /System/Library/Receipts/com.apple.pkg.XcodeExtensionSupport.bom
    sudo rm -rf /System/Library/Receipts/com.apple.pkg.XcodeExtensionSupport.plist
    sudo rm -rf /System/Library/Receipts/com.apple.pkg.XcodeSystemResources.bom
    sudo rm -rf /System/Library/Receipts/com.apple.pkg.XcodeSystemResources.plist
    sudo rm -rf /private/var/db/receipts/com.apple.pkg.Xcode.bom