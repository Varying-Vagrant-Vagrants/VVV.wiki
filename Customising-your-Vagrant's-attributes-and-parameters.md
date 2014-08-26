It is possible to override the base settings of a Vagrant box, as assigned in the [`Vagrantfile`](https://github.com/Varying-Vagrant-Vagrants/VVV/blob/master/Vagrantfile) using a `Customfile`, placed in the same directory as the `Vagrantfile`.

For example, if you want to override and change the memory assigned to the Vagrant box by Virtualbox to `1024`, you can use this code in a `Customfile` placed alongside the `Vagrantfile`:

```ruby
config.vm.provider :virtualbox do |v|
  v.customize ["modifyvm", :id, "--memory", 1024]
end
```

`Customfile` is ignored by Git.