🐧 Instalação do Ubuntu 24.04 pelo Terminal (WSL) – 2026

Este guia mostra como instalar o Ubuntu 24.04 no Windows usando o WSL (Windows Subsystem for Linux) diretamente pelo PowerShell.

📋 Pré-requisitos

Ter Windows 10 ou Windows 11

Ter acesso de administrador

Ter conexão com a internet

⚙️ Passos para instalar
1️⃣ Abrir o PowerShell como Administrador

Clique no Menu Iniciar

Digite PowerShell

Clique com botão direito em Windows PowerShell

Clique em Executar como administrador

2️⃣ Instalar o WSL

Digite o comando abaixo no terminal:

wsl --install

Esse comando irá:

Instalar o WSL

Instalar o kernel Linux

Baixar uma distribuição Linux padrão

Depois disso, reinicie o computador.

3️⃣ Ver distribuições disponíveis

Execute o comando:

wsl --list --online

ou

wsl -l -o

Esse comando mostra as distribuições disponíveis como:

Ubuntu

Ubuntu-22.04

Ubuntu-24.04

Debian

Kali Linux

4️⃣ Instalar o Ubuntu 24.04

Execute o comando:

wsl --install -d Ubuntu-24.04

O sistema irá baixar e instalar automaticamente o Ubuntu 24.04.

5️⃣ Criar usuário Linux

Quando o Ubuntu abrir pela primeira vez:

Digite um nome de usuário

Enter new UNIX username:

Digite uma senha

Enter new UNIX password:

⚠️ A senha não aparece na tela enquanto digita.

6️⃣ Atualizar o sistema

Após instalar o Ubuntu, execute:

sudo apt update
sudo apt upgrade -y

Isso atualiza todos os pacotes do sistema.

7️⃣ Verificar versão do Ubuntu

Para verificar se instalou corretamente:

lsb_release -a

Saída esperada:

Ubuntu 24.04 LTS
🚀 Comandos úteis do WSL

Listar distribuições instaladas

wsl -l -v

Abrir Ubuntu

wsl

Desligar WSL

wsl --shutdown

✅ Agora você tem o Ubuntu 24.04 rodando dentro do Windows usando WSL.
