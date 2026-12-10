# Term Studio

Term Studio brings a familiar VS Code editing workflow to your terminal. Use the same editor and shortcuts at your development machine and on a server. Open the checkout on the machine where you want to work, then read, edit, and compile the project with the tools installed there. Over SSH, Term Studio and your compiler run on the server.

The interface takes its cues from Borland C++ 3.1. It has blue editor windows, framed dialogs, keyboard menus, and visible scrollbars, with mouse selection and clickable controls in a compatible terminal.

![Term Studio editing a long file from Polkadot SDK](media/editor.png)

## Real-time editor demo

[![Watch the real-time demo of typing, moving the caret, and scrolling](media/source-navigation.png)](media/editor-demo.mp4)

The recording shows how quickly the editor responds to typing, arrow-key caret movement, and scrolling in a Polkadot SDK checkout. It plays at actual speed. The edits shown in the demo were unsaved. [Polkadot SDK project](https://github.com/paritytech/polkadot-sdk)

## Download

Installer downloads will appear on the [Releases page](https://github.com/hand-coders/term-studio/releases) after publication. Once a release is available, replace `VERSION` below with its numeric version. The macOS disk image covers Apple Silicon and Intel. The Windows and Linux packages are for x86-64.

| Platform | Asset name |
| --- | --- |
| macOS | `term-studio-VERSION-ts-macos.dmg` |
| Windows | `term-studio-VERSION-ts-windows.msi` |
| Ubuntu | `term-studio-VERSION-ts-ubuntu.deb` |
| Other Linux | `term-studio-VERSION-ts-linux.tar.gz` |

Use a terminal that supports Unicode and mouse input. Install your project’s compiler and build tools on the machine where you edit and build.

## macOS

1. Install Node.js 24 from the official macOS installer and verify that `node --version` works in Terminal or iTerm2. Install Git if your project uses it. [Node.js downloads](https://nodejs.org/en/download)
2. Open the downloaded DMG. Run `install.sh` from the mounted image. It selects the binary for your Mac and installs it in `/Applications/TermStudio` by default.

```sh
version=VERSION
mount_dir="$(mktemp -d)"
hdiutil attach "$HOME/Downloads/term-studio-$version-ts-macos.dmg" -nobrowse -readonly -mountpoint "$mount_dir"
bash "$mount_dir/install.sh"
hdiutil detach "$mount_dir"
rmdir "$mount_dir"
```

Add the following line to `~/.zshrc` for new terminal sessions. Add it to `~/.bashrc` if you use Bash.

```sh
export PATH="/Applications/TermStudio:$PATH"
```

Open a new terminal, change to your project directory, and run `tstudio .`.

## Windows

1. Install the x64 Microsoft Visual C++ Redistributable. Install Git if your project uses it. Use Windows Terminal for mouse support. [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)
2. Open the x64 MSI and complete the installer. The default per-user location is `%LOCALAPPDATA%\Programs\TermStudio`.
3. Add the installation directory to your user PATH using **Edit environment variables for your account**, or run the following in PowerShell.

```powershell
$dir = Join-Path $env:LOCALAPPDATA 'Programs\TermStudio'
$userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
$entries = @($userPath -split ';' | Where-Object { $_ })
if ($entries -notcontains $dir) {
    [Environment]::SetEnvironmentVariable('Path', (($entries + $dir) -join ';'), 'User')
}
```

Open a new Windows Terminal window and run `tstudio .` from your project directory.

## Ubuntu

Use the x86-64 DEB on Ubuntu 26.04. APT installs the package dependencies, including a compatible Node.js version. The installer puts `tstudio` in `/usr/bin`, which is already on the usual PATH. [Ubuntu package management](https://documentation.ubuntu.com/server/how-to/software/package-management/)

```sh
version=VERSION
cd "$HOME/Downloads"
sudo apt-get update
sudo apt-get install -y ca-certificates git ripgrep nodejs
sudo apt-get install "./term-studio-$version-ts-ubuntu.deb"
tstudio .
```

Run the last command from your project directory to open that workspace.

## CentOS Stream and other Linux distributions

Use the x86-64 tarball. Install Git, Ripgrep, CA certificates, and the standard C/C++ runtime for your distribution. Install Node.js 24 and make it available as `node` or `node-24`. Use the official Node.js 24 Linux x64 download if your distribution supplies an older version. [Node.js downloads](https://nodejs.org/en/download)

```sh
# Debian
sudo apt-get update
sudo apt-get install -y ca-certificates git ripgrep libc6 libstdc++6

# Fedora
sudo dnf install -y ca-certificates git ripgrep glibc libstdc++ nodejs24

# CentOS Stream
sudo dnf install -y ca-certificates git glibc libstdc++
sudo dnf install -y ripgrep
```

On CentOS Stream, enable the appropriate EPEL repositories first if `dnf` cannot find Ripgrep. [EPEL setup](https://docs.fedoraproject.org/en-US/epel/getting-started/)

```sh
version=VERSION
mkdir -p "$HOME/.local/opt"
tar -xzf "$HOME/Downloads/term-studio-$version-ts-linux.tar.gz" -C "$HOME/.local/opt"
export PATH="$HOME/.local/opt/TermStudio:$PATH"
```

Add that `export PATH` line to your shell startup file, such as `~/.bashrc` or `~/.zshrc`. Then run `tstudio .` from your project directory.

## Work locally or over SSH

```sh
tstudio              # Open an empty workbench
tstudio .            # Open the current project folder
tstudio README.md    # Open a file
```

On a server, install Term Studio and the project’s tools, then connect over SSH and run it from the checkout.

```sh
ssh user@development-server
cd ~/projects/example
tstudio .
```

Open the integrated terminal from the **Terminal** menu to run the project’s ordinary build commands. For example, a project configured with CMake can use `cmake -S . -B build` followed by `cmake --build build`.

## More views

![Two source files open in the editor tab strip](media/open-files.png)

![Command Palette filtered to navigation actions](media/command-palette.png)
