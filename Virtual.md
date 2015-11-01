Esta página reúne tudo que se refere a virtualização, seja de utilidade para a nova distribuição ou para o processo de remasterização.

# Virtualbox

Não verdade este software não pertencerá propriamente a nossa distribuição. Ele é totalmente necessário no desenr é possívelolar do processo de remasterização.

Para que a área de transferência seja compartilhada entre host (hospedeiro) e guest (convidado), é preciso instalar o Pacote de Extensões que pode ser baixado do site oficial. Em seguida, deve-se reinstalar as extensões de convidado na máquina virtualizada, e ativar a aceleração 3D nas configurações da mesma. 

Tutorial: 

- [How to enable Unity 3D support in Ubuntu 12.04 64 bit virtual box with host Windows 7 64 bit?](http://askubuntu.com/questions/328459/how-to-enable-unity-3d-support-in-ubuntu-12-04-64-bit-virtual-box-with-host-wind)

Aprendizados:

1. Não criar disco dinamicamente alocado, sob pena de perder o trabalho posteriormente. Caso se faça necessário, depois haverá como mudar o tamanho do disco virtual: [Resizing Virtual drive](http://askubuntu.com/questions/101715/resizing-virtual-drive)