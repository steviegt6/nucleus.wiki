# Installation

## Finding your Discord installation.

The following are command installation paths, if you are using Canary or PTB or any other build, please adjust accordingly:

- **Windows:** `%localappdata%\Discord\app-1.x.xxx\resources\app.asar`
- **Linux:** Depends on the installation method—find your binary's path and then add `/resources/app.asar`.
- **macOS:** `/Applications/Discord.app/Contents/Resources/app.asar`

## Replacing your `app.asar` file.

1. Grab the binary from the [latest nightly release](https://github.com/steviegt6/nucleus/releases/download/nightly/app.asar).
2. Find your vanilla `app.asar` (see previous section).
3. Create a backup of your original file.
4. Move the downloaded `app.asar` to the directory that contained the vanilla `app.asar`.
5. Restart Discord via the system tray or by killing its process directly and starting it again. You may confirm that `nucleus` is installed correctly by scrolling to the bottom of the Settings sidebar.

## Uninstalling `nucleus`.

1. Find the backed-up `app.asar` file.
2. Replace the current `app.asar` file with that one.