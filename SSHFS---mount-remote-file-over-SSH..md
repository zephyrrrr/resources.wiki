# Introduction

When access remote server with ssh, U can use vim as code editor.
But sometimes, I want to use visual code editor( eclipse, pycharm... etc ) instead of vim.

SSHFS is make this possible.
Mount remote file at local.

# Installing
### On Ubnutu
sudo apt-get install sshfs

### On Windows
https://github.com/dokan-dev/dokany/releases/download/0.7.3-RC/DokanInstall_0.7.3-RC.exe
https://github.com/dimov-cz/win-sshfs/releases/download/1.5.12.5/Release1.5.12.5.zip

-- https://win-sshfs.googlecode.com/files/win-sshfs-0.0.1.5-setup.exe

# Usage
sudo sshfs user@server:/home/test /local/test