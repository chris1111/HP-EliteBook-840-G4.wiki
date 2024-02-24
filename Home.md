Welcome to the HP-EliteBook-840-G4 wiki!

#### Prerequisite: `Xcode` installed
 Command Line Tools (CLT) for Xcode (from `xcode-select --install` or [Developer Apple Command Line Tools](https://developer.apple.com/download/all/)

### Build project from command in macOS
```
git clone https://github.com/chris1111/HP-EliteBook-840-G4.git

cd $HOME/HP-EliteBook-840-G4/HP\ Elitebook\ 840\ G4

xcodebuild -project ./HP\ EliteBook\ 840\ G4.xcodeproj -alltargets -configuration Release CONFIGURATION_BUILD_DIR=$HOME/HP-EliteBook-840-G4
```
