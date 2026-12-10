Vagrant.configure("2") do |config|

  config.vm.box = "ubuntu/jammy64"

  config.vm.hostname = "servidor-hardening"

  # Rede privada para acesso pelo computador hospedeiro
  config.vm.network "private_network", ip: "192.168.56.10"

  # Acesso opcional ao servidor web pelo Windows
  config.vm.network "forwarded_port",
    guest: 80,
    host: 8080,
    host_ip: "127.0.0.1",
    auto_correct: true

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus = 2
    vb.name = "Servidor-Hardening"
  end

end