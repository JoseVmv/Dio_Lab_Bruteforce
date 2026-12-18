# SSH Brute Force Lab --- Auditoria de autenticação com Medusa

> Projeto prático desenvolvido em ambiente controlado para estudar
> tentativas automatizadas de autenticação SSH, observar os resultados e
> compreender a importância de mecanismos de proteção.

## 1. Visão geral

Este projeto demonstra uma simulação de força bruta contra um serviço
SSH utilizando **Medusa**. O laboratório foi montado em um computador
Windows, com o **Ubuntu no WSL** atuando como máquina de origem dos
testes e uma **máquina virtual Ubuntu no Oracle VirtualBox** funcionando
como servidor de destino.

O objetivo foi reproduzir, em uma rede de laboratório, um cenário
simples de tentativas repetidas de autenticação: preparar o serviço SSH,
confirmar a conectividade entre os ambientes, criar uma pequena lista de
senhas de teste, executar o Medusa e identificar o resultado da
tentativa bem-sucedida.

Todos os testes descritos foram direcionados à máquina virtual de
laboratório, no endereço `192.168.10.17`. Não utilize este procedimento
contra sistemas, contas ou redes sem autorização explícita.

## 2. Objetivos

-   Preparar dois ambientes Linux em um computador Windows.
-   Configurar um servidor SSH em uma VM Ubuntu.
-   Validar a comunicação de rede entre o Ubuntu WSL e a VM.
-   Instalar e utilizar o Medusa para testar autenticação SSH.
-   Entender o papel de uma wordlist em uma tentativa automatizada.
-   Registrar e interpretar o resultado apresentado pela ferramenta.
-   Identificar medidas que reduzem a exposição a ataques de força
    bruta.

## 3. Arquitetura do laboratório

  -----------------------------------------------------------------------
  Componente              Função                  Ambiente
  ----------------------- ----------------------- -----------------------
  Windows                 Sistema operacional     Computador físico
                          hospedeiro              

  Ubuntu WSL              Origem das conexões e   WSL no Windows
                          execução do Medusa      

  Ubuntu Server/Desktop   Alvo de laboratório,    Máquina virtual no
                          executando SSH          VirtualBox

  Medusa                  Automação de tentativas Ubuntu WSL
                          de autenticação         

  OpenSSH Server          Serviço remoto testado  VM Ubuntu
  -----------------------------------------------------------------------

**Endereço IP do alvo:** `192.168.10.17`\
**Serviço testado:** SSH, TCP/22\
**Usuário de laboratório:** `labssh`

O Ubuntu WSL foi utilizado como ambiente atacante, enquanto a VM Ubuntu
hospedou o serviço SSH.

## 4. Preparação do servidor SSH

Na máquina virtual Ubuntu, o serviço OpenSSH Server foi instalado e
iniciado. Os comandos utilizados para preparar esse serviço são:

``` bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

Foi criado um usuário dedicado ao laboratório, evitando o uso de uma
conta pessoal:

``` bash
sudo adduser labssh
```

O serviço pode ser verificado com:

``` bash
sudo ss -tlnp | grep :22
```

E o endereço IP da VM pode ser consultado com:

``` bash
ip addr
```

A porta TCP/22 é a porta padrão do SSH. Para que o teste funcione, o
serviço precisa estar ativo e acessível a partir da máquina de origem.

## 5. Validação da conectividade

Antes de executar o teste de autenticação, foi verificado se o Ubuntu
WSL conseguia alcançar a VM.

Comando executado no WSL:

``` bash
ping 192.168.10.17 -c 4
```

A captura de tela mostra quatro respostas ICMP recebidas do endereço
`192.168.10.17`, sem perda de pacotes. Isso indica que havia
conectividade IP entre o ambiente WSL e a máquina virtual naquele
momento.

## 6. Instalação do Medusa

No Ubuntu WSL, o Medusa foi instalado por meio do gerenciador de pacotes
APT:

``` bash
sudo apt update
sudo apt install medusa -y
```

O Medusa é uma ferramenta de auditoria que automatiza tentativas de
autenticação contra diferentes serviços por meio de módulos. Neste
laboratório foi utilizado o módulo SSH (`-M ssh`).

Após a instalação, a ferramenta pode ser chamada com:

``` bash
medusa
```

## 7. Criação da wordlist

Foi criado um arquivo chamado `passwords.txt` no diretório de trabalho
do laboratório. Ele contém uma lista pequena e controlada de senhas de
teste.

A edição foi feita com:

``` bash
nano passwords.txt
```

Uma wordlist é um arquivo de texto com candidatos a senha. A ferramenta
percorre esses valores e tenta autenticar com eles, de acordo com os
parâmetros fornecidos.

## 8. Execução da simulação com Medusa

O teste foi executado no Ubuntu WSL contra o endereço da VM:

``` bash
medusa -h 192.168.10.17 -u labssh -P passwords.txt -M ssh -t 2 -f -O medusa_results.txt
```

### Significado dos parâmetros

  -----------------------------------------------------------------------
  Parâmetro                           Significado
  ----------------------------------- -----------------------------------
  `-h 192.168.10.17`                  Define o host de destino.

  `-u labssh`                         Define o usuário que será testado.

  `-P passwords.txt`                  Informa o arquivo de senhas
                                      candidatas.

  `-M ssh`                            Seleciona o módulo de autenticação
                                      SSH.

  `-t 2`                              Define duas tarefas/threads
                                      paralelas.

  `-f`                                Interrompe a execução ao encontrar
                                      uma credencial válida no host.

  `-O medusa_results.txt`             Salva a saída da execução no
                                      arquivo indicado.
  -----------------------------------------------------------------------

O teste foi limitado a um único usuário e a uma wordlist pequena, em
ambiente próprio e controlado.

## 9. Resultado observado

A saída apresentada pelo Medusa registrou as tentativas realizadas
contra o host `192.168.10.17`, utilizando o usuário `labssh`.

Na captura de tela, a ferramenta percorreu **21 candidatos de senha**.
As primeiras tentativas foram identificadas como verificações de conta
(`ACCOUNT CHECK`). Ao final, o Medusa apresentou uma linha
`ACCOUNT FOUND`, indicando que uma das senhas da lista permitiu
autenticação para o usuário testado.

A mensagem final `SUCCESS` confirma que a ferramenta identificou uma
combinação válida no serviço SSH. Isso demonstra, dentro das condições
deste laboratório, que uma senha presente na wordlist era suficiente
para autenticar na conta de teste.


**Aviso:** este laboratório foi concebido para fins educacionais, em
infraestrutura própria e isolada. Realize testes de autenticação somente
em sistemas para os quais você tenha autorização explícita.
