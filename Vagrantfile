Vagrant.configure("2") do |config|
  # Box que FUNCIONA con contraseña
  config.vm.box = "generic/ubuntu2004"
  
  # FORZAR autenticación por contraseña
  config.ssh.username = "vagrant"
  config.ssh.password = "vagrant"
  config.ssh.insert_key = false
  config.ssh.pty = true
  
  # Deshabilitar autenticación por clave
  config.ssh.private_key_path = []
  
  # Configurar puerto SSH
  config.vm.network "forwarded_port", guest: 22, host: 2222

  config.vm.network "private_network", ip: "192.168.33.10"
  
  # Configuración VirtualBox
  config.vm.provider "virtualbox" do |vb|
    vb.name = "cluster-practica"
    vb.memory = 2048
    vb.cpus = 2
  end
  
  # Provisioning básico
  config.vm.provision "shell", inline: <<-SHELL
    echo "🔧 Configurando SSH para aceptar contraseñas..."
    sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/g' /etc/ssh/sshd_config
    sudo sed -i 's/PasswordAuthentication no/#PasswordAuthentication no/g' /etc/ssh/sshd_config
    sudo systemctl restart ssh
    
    echo "✅ SSH configurado para autenticación por contraseña"
    echo "Usuario: vagrant"
    echo "Contraseña: vagrant"
  SHELL
end