| ⚠️ **Our Docs Have Moved!** |
|:------------- |
| These are old instructions for VVV v1.x, and might not work in VVV 2+.|
| [🔗 Visit the VVV site for the latest documentation](https://varyingvagrantvagrants.org/)      |

---

In VVV 2+ you can do this from the main config file, refer to the latest docs for details

---
It is possible to override the base settings of a Vagrant box, as assigned in the [`Vagrantfile`](https://github.com/Varying-Vagrant-Vagrants/VVV/blob/master/Vagrantfile) using a `Customfile`, placed in the same directory as the `Vagrantfile`.

For example, if you want to override and change the memory assigned to the Vagrant box by Virtualbox to `2048` and the processor CPUs to `4`, you can use this code in a `Customfile` placed alongside the `Vagrantfile`:
```ruby
config.vm.provider "virtualbox" do |v|
  v.memory = 2048
  v.cpus = 4
end
```
For Vagrant versions older than 1.4, you will need to use this instead:
```ruby
config.vm.provider :virtualbox do |v|
  v.customize ["modifyvm", :id, "--memory", 2048]
  v.customize ["modifyvm", :id, "--cpus", 4]
end
```

The `Customfile` is ignored by Git.

After adding or modifying your `Customfile`, you will of course need to run `vagrant halt` if Vagrant is running and then run `vagrant up`, before the changes will take effect.