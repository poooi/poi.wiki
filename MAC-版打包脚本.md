## @yukixz Version
``` bash
#!/bin/bash

POI_VERSION='5.0.0'
ELECTRON_VERSION='0.34.3'

download_electron () {
    if [[ ! -d Electron.app ]]; then
        # TODO: Automatic download Electron.app.
        # wget "https://github.com/atom/electron/releases/download/v${ELECTRON_VERSION}/electron-v${ELECTRON_VERSION}-darwin-x64.zip"
        echo "!! Downloading Electron ${ELECTRON_VERSION}..."
        echo "ERROR: Please download Electron.app manually."
        exit 1
    fi
}

build_electron () {
    echo "!! Building Electron..."
    mv Electron.app Poi.app
    APP_ROOT='Poi.app/Contents'

    # Information
    plutil -replace CFBundleName -string Poi ${APP_ROOT}/Info.plist
    plutil -replace CFBundleDisplayName -string Poi ${APP_ROOT}/Info.plist
    plutil -replace CFBundleIdentifier -string com.github.poi ${APP_ROOT}/Info.plist
    plutil -replace CFBundleVersion -string ${POI_VERSION} ${APP_ROOT}/Info.plist
    plutil -replace CFBundleShortVersionString -string ${POI_VERSION} ${APP_ROOT}/Info.plist
    
    # Executable
    # TODO: Modify Electron Helper.app in `~.app/Frameworks/`
    plutil -replace CFBundleExecutable -string Poi ${APP_ROOT}/Info.plist
    mv ${APP_ROOT}/MacOS/Electron ${APP_ROOT}/MacOS/Poi
    
    # Icon
    plutil -replace CFBundleIconFile -string poi.icns ${APP_ROOT}/Info.plist
    mv ${APP_ROOT}/Resources/atom.icns ${APP_ROOT}/Resources/poi.icns
    [[ -f poi.icns ]] && cp poi.icns ${APP_ROOT}/Resources/poi.icns
}

build_poi () {
    echo "!! Building Poi..."
    mkdir -p Poi.app/Contents/Resources/app/
    echo "Please put app into Poi.app/Contents/Resources/app" && read
}

package () {
    echo "!! Packaging..."

    hdiutil create -format UDRW -srcfolder Poi.app tmp.dmg
    hdiutil attach tmp.dmg

    pushd /Volumes/Poi >/dev/zero
    ln -s /Applications
    popd >/dev/zero

    osascript <<EOF
tell application "Finder"
 tell disk "Poi"
       open
       set current view of container window to icon view
       set toolbar visible of container window to false
       set statusbar visible of container window to false
       set the bounds of container window to {400, 100, 1000, 500}
       set viewOptions to the icon view options of container window
       set arrangement of viewOptions to not arranged
       set icon size of viewOptions to 150
       set position of item "Poi.app" of container window to {200, 170}
       set position of item "Applications" of container window to {450, 170}
       close
 end tell
end tell
EOF

    # Copy DS_Store from Asepsis
    pushd /Volumes/Poi >/dev/zero
    Asepsis_DS_Store='/usr/local/.dscage/Volumes/Poi/_DS_Store'
    [[ -f ${Asepsis_DS_Store} ]] && cp ${Asepsis_DS_Store} .DS_Store
    popd >/dev/zero

    hdiutil detach disk2s1
    hdiutil convert tmp.dmg -format UDBZ -o "Poi-${POI_VERSION}-osx-x64.dmg"
}

if [[ -z $PS1 ]] then
    ROOT=$(pwd)
    cd ${ROOT} && build_electron
    cd ${ROOT} && build_poi
    cd ${ROOT} && package
fi
```

