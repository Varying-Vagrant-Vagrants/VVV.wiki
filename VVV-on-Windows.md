## Gettings Started

### The Chocolatey Way
1. Install [Chocolatey](https://chocolatey.org/) - Instructions are directly on the homepage
  - CMD: `@powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin`
  - PS: `iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))`

  > Remember to open a new CMD/PS
2. Install VirtualBox
  - CMD/PS: `cinst virtualbox -y`
3. Install Vagrant
  - CMD/PS: `cinst vagrant -y`
4. Continue with (4.) of [The First Vagrant Up](https://github.com/Varying-Vagrant-Vagrants/VVV#the-first-vagrant-up) (to be extended)

## Tools
- [Vagrant Manager for Windows](http://vagrantmanager.com/windows/)
  - [Current Releases](https://github.com/lanayotech/vagrant-manager-windows/releases)
  - Chocolatey CMD/PS: `cinst vagrant-manager -y`