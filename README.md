# NamsecClipGrab Installer

This repository contains the Debian (Ubuntu, Mint, etc.) installer package for the NamsecClipGrab application.

## Installation

To install the application, download the `.deb` file from this repository and run the following command in your terminal from the directory where you downloaded the file:

```bash
sudo dpkg -i namsec-clipgrab_1.0_amd64.deb
```

If you encounter any dependency errors after running the command above, run the following command to automatically fix them:

```bash
sudo apt-get -f install
```

After installation, you should be able to find and launch "NamsecClipGrab" from your system's application menu.
