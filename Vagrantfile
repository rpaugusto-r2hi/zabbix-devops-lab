# -*- mode: ruby -*-
# vi: set ft=ruby :

require "yaml"

config_path = File.join(__dir__, "config", "lab.yml")
lab_config = YAML.load_file(config_path)

lab = lab_config.fetch("lab")
vm = lab_config.fetch("vm")

Vagrant.configure("2") do |config|

  config.vm.box = vm.fetch("box")
  config.vm.hostname = lab.fetch("hostname")

  config.vm.network "private_network",
    ip: vm.fetch("ip")

  config.vm.provider "virtualbox" do |vb|
    vb.name = lab.fetch("hostname")
    vb.memory = vm.fetch("memory")
    vb.cpus = vm.fetch("cpus")
  end

  config.vm.provision "ansible_local" do |ansible|
    ansible.playbook = "ansible/site.yml"
  end

end