# Introduction

The simplest way to run lila on Windows is to simply use the [Docker image](https://github.com/lichess-org/lila-docker). It will set up and run all programs and services required for lila inside a container. You can then read the [Linux instructions](https://github.com/ornicar/lila/wiki/Lichess-Development-Onboarding) for instructions on how to build and run lila itself and additional Lichess services like fishnet and for further instructions on seeding your database, gaining admin access, troubleshooting, etc.

An alternative is [enabling the Windows Subsystem for Linux](https://docs.microsoft.com/windows/wsl/install-win10), installing an operating system, and again following the [Linux instructions](https://github.com/ornicar/lila/wiki/Lichess-Development-Onboarding).

If you're running Ubuntu using WSL, then you'll run into problems when installing some of the required packages because `apt-key` is bugged in WSL. But there's a workaround - all `apt-key` commands you come across have to be rewritten in the way as described in this issue comment: https://github.com/Microsoft/WSL/issues/3286#issuecomment-395980867

You may run into some problems with redis and mongodb using WSL. [Follow these instructions for redis](https://redislabs.com/blog/redis-on-windows-10/) and [these instructions for mongodb](https://github.com/michaeltreat/Windows-Subsystem-For-Linux-Setup-Guide/blob/master/readmes/installs/MongoDB.md)

# IntelliJ on WSL

When using WSL, you can store your project on either the Linux filesystem (`~/lila`) or the Windows filesystem (`/mnt/c/lila`). Using the Linux filesystem is much better as all operations (compiling, git, etc.) are faster. However, IntelliJ will misbehave if you try to open a project on the Linux filesystem directly.

Fortunately, there's a solution - IntelliJ's **Remote Development** feature. When you start IntelliJ, look for WSL under Remote Development. Follow the instructions to create a new WSL project, choosing the same IDE version as you have installed and choosing your project directory under the network share (`\\wsl.localhost\Ubuntu\home\user\lila`). Once setup is complete you should have a working IDE tied to the WSL instance, and all features (language servers, terminals, etc.) should work natively.

# Developing Lila on Windows 11 with WSL2 + Docker Desktop

> **Warning**: Developing in a pure Linux environment is more strongly recommended.  
> There is interaction between WSL2 and the host machine, which may cause WSL2 to delete data on the host machine.

## 1. Installing WSL2

If you only need Ubuntu, simply run:

```powershell
wsl --install
```

If you want to use another distribution (Kali is used as an example here):

```powershell
# Install only WSL, without installing any distribution (a restart is required after installation)
wsl --install --no-distribution

# Install Kali, name it KALI, specify a custom installation location, enable network download, and do not start it automatically after the download is complete
wsl --install kali-linux --name KALI --location "D:\Database\Machines\WSL2" --web-download -n

# Manually start Kali
wsl --distribution KALI
```

The first time you start Kali, you will be asked to set a username and password. After entering the system, update first:

```bash
sudo apt update
sudo apt upgrade -y
```

## 2. Installing Docker Desktop (Windows AMD64)

Docker Desktop is installed on the system drive by default. It is recommended to migrate its disk image to a partition with more space:

**Settings → Resources → Advanced → Disk image location**, and change it to the target location.

Then, in **WSL integration**:
- Enable **Enable integration with my default WSL distro**
- Under **Enable integration with additional distros**, check the newly installed **KALI**

Click **Apply & restart**, then restart the device.

## 3. Running Lila

Open Docker Desktop and wait for it to finish initializing, then enter the Kali WSL2 and follow the instructions for [lila-docker](https://github.com/lichess-org/lila-docker):

```bash
# Clone the repository
git clone https://github.com/lichess-org/lila-docker

# Start the services
cd lila-docker
./lila-docker start
```

The script will prompt you to choose a mode; for development, choose **Advanced**. It will then automatically download about **8-10 GB** of data; just wait for it to finish.

## 4. Switch `~/lila-docker/repos/lila` to your forked lila

First, clone your forked lila repository to your local machine:

```bash
cd ~
mkdir lichess-dev
cd lichess-dev
git clone https://github.com/YOUR-GITHUB-USERNAME/lila
```

Then navigate to the `~/lila-docker/repos/` directory:

```bash
cd ~/lila-docker/repos
```

Move the lila that came with lila-docker to another location as a backup:

```bash
mv lila lila-backup
```

Next, create a symlink in `~/lila-docker/repos/` pointing to your forked lila:

```bash
ln -s ~/lichess-dev/lila lila
```

Once done, a symlink named `lila` will appear in the `~/lila-docker/repos/` directory, pointing to your forked lila repository. From now on, you can develop in either `~/lila-docker/repos/lila` or `~/lichess-dev/lila` — they are actually the same directory. Since this is your own fork, any changes you make can be committed to your forked lila repository on GitHub.

## 5. Configure Local Git

1. Set Git Username and Email

Everything in WSL2 is brand new, and Git is no exception, so you need to configure it first:

```bash
# Set global username
git config --global user.name "Your GitHub Username"

# Set global email (must match your GitHub account email)
git config --global user.email "your-github-email@example.com"   # or the privacy email provided by GitHub (if you value your privacy)
```

Verify the config:

```bash
git config --global --list
```

2. Generate an SSH Key

Generate a new SSH key:

```bash
ssh-keygen -t ed25519 -C "your-github-email@example.com"
```

Start the SSH agent and add the key (to prevent it from being lost after restarting WSL):

> If you set a passphrase for your SSH key, you will be prompted to enter it on every pull or push unless you perform this step!

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

View and copy your public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to GitHub. Please refer to:
[Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

Test whether the connection is successful:

```bash
ssh -T git@github.com
```

If you see a message like `Hi your-username! You've successfully authenticated...`, the config is successful!

3. Switch the Locally Cloned lila from HTTPS to SSH Protocol

First, navigate to your lila directory:

```bash
cd ~/lichess-dev/lila
```

Check the current remote URL:

```bash
git remote -v
```

You will see output similar to this, with the URL starting with `https://`:

```
origin  https://github.com/your-username/lila.git (fetch)
origin  https://github.com/your-username/lila.git (push)
```

Change the URL to SSH format:

```bash
git remote set-url origin git@github.com:your-username/lila.git
```

Verify the change:

```bash
git remote -v
```

The output should now be in the `git@github.com:...` format.

Now you can perform any operations on lila, such as pulling updates or pushing changes.

## 6. Common Git Operations

Pull remote updates:

```bash
# Stash all uncommitted changes
git stash

# Fetch the latest information from the remote
git fetch origin

# Rebase the remote master branch onto your local current branch
# (If you are using the main branch, replace master with main)
git pull --rebase origin master
```

Restore local changes:

If you stashed changes earlier, you can now reapply them:

```bash
git stash pop
```

Verify the update was successful:

```bash
git status
git log -1
```

Push local changes to the remote repository:

```bash
# Check the current status of your changes
git status

# View the specific changes
# View changes to a specific file (replace <filename> with the actual filename)
git diff <filename>

# Or view all unstaged changes
git diff

# Add changes to the staging area
# If you only want to commit specific files (recommended, safer)
git add <filename1> <filename2>

# If you want to commit all modified files in the current directory
git add .

# Commit the changes
git commit -m "your commit message"

# Push to your GitHub Fork repository
# If you are on the main or master branch
git push origin main
# or
git push origin master
```

(If you created a new test branch, such as `test-i18n`, use `git push -u origin test-i18n`)

Now you can develop the lila project on Windows 11 to your heart's content!

## 7. FAQ

Q1:  
If you need to download through a proxy, please click "Network" in WSL Settings and change the network mode to "Mirrored".

Q2:  
If you encounter a 500 error when building ui.Dockerfile, please enable the proxy's TUN mode to force all traffic through the proxy, which will resolve the issue.

Q3: WSL2 `ext4.vhdx` disk space grows unexpectedly  

1. Find and delete large build artifacts in WSL:  
```bash
# Find the largest directories in your project
sudo du -h --max-depth=1 ~/lichess-dev/lila 2>/dev/null | sort -rh | head -20
94G     /home/Zhuge/lichess-dev/lila
93G     /home/Zhuge/lichess-dev/lila/target
654M    /home/Zhuge/lichess-dev/lila/.git
353M    /home/Zhuge/lichess-dev/lila/node_modules
151M    /home/Zhuge/lichess-dev/lila/public
...

sudo du -h --max-depth=1 ~/lichess-dev/lila/target 2>/dev/null | sort -rh | head -20
93G     /home/Zhuge/lichess-dev/lila/target
92G     /home/Zhuge/lichess-dev/lila/target/bg-jobs
485M    /home/Zhuge/lichess-dev/lila/target/global-logging
325M    /home/Zhuge/lichess-dev/lila/target/out
...

ls -lah ~/lichess-dev/lila/target/bg-jobs/
total 2.2M
drwxr-xr-x 552 root root  20K Sep 20 09:05 .
drwxr-xr-x   7 root root 4.0K Sep 17 07:25 ..
drwxr-xr-x   4 root root 4.0K Sep 20 06:44 sbt_106039d4
drwxr-xr-x   4 root root 4.0K Sep 17 08:11 sbt_106f3b
drwxr-xr-x   4 root root 4.0K Sep 20 07:05 sbt_117d3619
drwxr-xr-x   4 root root 4.0K Sep 20 07:46 sbt_11c043bc
drwxr-xr-x   4 root root 4.0K Sep 20 06:21 sbt_11f9d4d1
drwxr-xr-x   4 root root 4.0K Sep 20 08:00 sbt_127a5368
drwxr-xr-x   4 root root 4.0K Sep 20 05:54 sbt_13036d0e
...

# Delete the bloated bg-jobs (or the entire target directory)
sudo rm -rf ~/lichess-dev/lila/target/bg-jobs/*
sudo rm -rf ~/lichess-dev/lila/target
```

2. Reclaim the space on Windows:  
```bash
# In WSL: Mark unused blocks
sudo fstrim -av
```

```powershell
# In Windows Terminal: Shutdown WSL first
wsl --shutdown

# Then compact the virtual disk (replace <PATH> with your actual ext4.vhdx path)
diskpart
select vdisk file="<PATH>\ext4.vhdx"
attach vdisk readonly
compact vdisk
detach vdisk
exit
```

> [Tip]  
> To make the disk shrink automatically in the future, run this in PowerShell instead of using `diskpart`:  
> `wsl --manage <DistroName> --set-sparse true`  
> 
> After enabling it, simply run `sudo fstrim -av` in WSL after deleting files, and the virtual disk will shrink automatically.
