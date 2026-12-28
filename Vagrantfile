# Máquina virtual para compilar y probar MLFQ con una CPU virtual.
# El directorio del repositorio (este directorio) se monta en /vagrant dentro de la VM,
# de modo que los cambios y los logs de evidencias/ se comparten con el anfitrión.
#
# bento/ubuntu-26.04 trae QEMU 11.x (>= 7.2, exigido por el Makefile) y
# gcc 15.x para RISC-V; evita el fallo del temporizador Sstc de QEMU 8.2
# (Ubuntu 24.04), quedejaba de generar interrupciones de reloj en bucles CPU.
Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-26.04"
  config.vm.hostname = "xv6-riscv"

  config.vm.provider "virtualbox" do |vb|
    vb.name = "xv6-riscv"
    vb.memory = 2048
    vb.cpus = 2
  end

  # Sincronización del repositorio actual: host "." <-> invitado "/vagrant".
  config.vm.synced_folder ".", "/vagrant", type: "virtualbox"

  config.vm.provision "shell", inline: <<-SHELL
    export DEBIAN_FRONTEND=noninteractive
    apt-get update
    apt-get install -y --no-install-recommends \
      build-essential make perl bc git \
      gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu \
      qemu-system-riscv
  SHELL
end
