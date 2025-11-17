Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"
  
  config.vm.define "dns" do |dns|
    dns.vm.hostname = "dns.lab.local"
    dns.vm.network "private_network", ip: "192.168.58.10"
  end

  config.vm.define "dhcp" do |dhcp|
    dhcp.vm.hostname = "dhcp.lab.local"  
    dhcp.vm.network "private_network", ip: "192.168.58.11"
  end

  config.vm.define "cliente" do |cliente|
    cliente.vm.hostname = "cliente.lab.local"
    cliente.vm.network "private_network", ip: "192.168.58.100"
  end
end