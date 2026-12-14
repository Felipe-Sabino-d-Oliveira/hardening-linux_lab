# RELATÓRIO TÉCNICO — HARDENING E AUDITORIA DE SERVIDORES LINUX

## 1. Introdução

A segurança de servidores Linux depende da adoção de medidas que reduzam a exposição a ameaças, controlem o acesso aos recursos e permitam identificar possíveis vulnerabilidades. Esse processo, conhecido como *hardening*, consiste no fortalecimento da configuração do sistema operacional por meio da remoção de componentes desnecessários, aplicação de políticas de acesso, configuração de mecanismos de proteção e manutenção contínua.

Esta atividade teve como objetivo implementar práticas de hardening em um servidor Linux, utilizando uma máquina virtual para simular um ambiente de infraestrutura. Foram trabalhados o inventário de serviços, a segurança do acesso remoto por SSH, a configuração de firewall, a proteção contra tentativas repetidas de autenticação, a atualização automática de pacotes e o princípio do menor privilégio.

Ao final, foi utilizada a ferramenta Lynis para realizar auditorias de segurança, permitindo comparar a situação inicial e a situação posterior às configurações implementadas.

## 2. Ambiente utilizado

O laboratório foi desenvolvido com os seguintes recursos:

| Componente | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server 22.04 LTS (Jammy Jellyfish) |
| Virtualização | Oracle VirtualBox |
| Gerenciamento da VM | Vagrant |
| Nome do servidor | servidor-hardening |
| Endereço de rede privada | 192.168.56.10 |
| Memória RAM | 2 GB |
| Processadores virtuais | 2 vCPUs |
| Auditoria de segurança | Lynis 3.0.7 |

A utilização de uma máquina virtual permitiu executar as alterações em um ambiente isolado, facilitando a realização de testes e a observação dos efeitos das configurações de segurança.

## 3. Desenvolvimento das atividades

### 3.1. Inventário inicial e redução da superfície de ataque

A primeira etapa consistiu no levantamento dos serviços em execução, das portas de rede abertas e dos pacotes instalados no sistema.

Foram utilizados comandos como `ss -tulpn`, `systemctl` e `dpkg` para identificar os serviços ativos, os processos associados às portas de comunicação e os pacotes presentes no ambiente.

O levantamento das portas identificou o SSH como o principal serviço de rede acessível externamente, utilizando a porta TCP 22. Também foram observados serviços locais de resolução DNS e comunicação DHCP, necessários ao funcionamento da máquina virtual.

Durante a análise dos pacotes, foram identificados componentes que não eram necessários à finalidade do laboratório. Entre eles, destacou-se o cliente Telnet, cujo protocolo transmite informações sem criptografia, incluindo credenciais de autenticação. Sua utilização em ambientes modernos de administração remota representa um risco, pois os dados transmitidos podem ser interceptados por terceiros em uma rede comprometida.

Por esse motivo, optou-se por não manter o Telnet como ferramenta de acesso remoto. É importante destacar que o SSH foi preservado como alternativa segura para administração do servidor.

Também foi identificado o pacote `irqbalance`, que estava instalado e em execução. Sua finalidade é distribuir interrupções de hardware entre os processadores, buscando otimizar o desempenho de sistemas multiprocessados.

Considerando que o ambiente consiste em uma máquina virtual destinada a testes de hardening e que essa funcionalidade não era necessária aos serviços oferecidos pelo servidor, optou-se pela remoção do pacote. A simulação prévia da operação pelo APT indicou que seria possível removê-lo sem remover o pacote agregador `ubuntu-standard`.

A remoção foi realizada sem executar a remoção automática de outras dependências, evitando alterações desnecessárias no ambiente.

#### Importância das instalações mínimas

Uma instalação mínima do Linux disponibiliza apenas os componentes necessários ao funcionamento do servidor. Isso reduz a quantidade de serviços, pacotes, bibliotecas e aplicações instalados.

Consequentemente, diminui a superfície de ataque, reduz o consumo de recursos e facilita a administração e a manutenção da segurança do ambiente.

A presença de menos componentes também significa menos elementos que precisam ser monitorados e atualizados. Entretanto, a remoção de pacotes deve ser precedida de uma análise de dependências, pois componentes aparentemente desnecessários podem ser exigidos por outros serviços ou pelo próprio sistema.

### 3.2. Fortalecimento do acesso remoto por SSH

O SSH (*Secure Shell*) é um protocolo utilizado para administrar sistemas remotamente por meio de uma conexão criptografada. Diferentemente de protocolos antigos, como Telnet, protege as informações transmitidas durante a comunicação.

Inicialmente, foi preparada uma autenticação baseada em chave criptográfica Ed25519. A chave pública foi adicionada ao arquivo `authorized_keys` do usuário administrativo, enquanto a chave privada permaneceu armazenada na máquina cliente.

Após validar o acesso por chave, foi criado o arquivo de configuração `/etc/ssh/sshd_config.d/99-hardening.conf`, contendo as seguintes diretivas:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
AllowUsers vagrant
```

As configurações aplicadas possuem as seguintes finalidades:

- **PermitRootLogin no:** impede a autenticação direta do usuário root pelo SSH.
- **PasswordAuthentication no:** desabilita a autenticação SSH por senha.
- **PubkeyAuthentication yes:** permite a autenticação baseada em chaves criptográficas.
- **MaxAuthTries 3:** limita a três as tentativas de autenticação por conexão.
- **AllowUsers vagrant:** restringe o acesso SSH ao usuário administrativo autorizado.

Após a configuração, foi realizada a validação da sintaxe com `sshd -t` e a consulta dos parâmetros efetivos com `sshd -T`. O serviço foi recarregado e o acesso por chave foi testado com sucesso.

Também foi realizado um teste de autenticação sem chave pública, que resultou em `Permission denied (publickey)`, demonstrando que a autenticação exclusivamente por senha estava desabilitada.

Essas medidas reduzem os riscos de acesso indevido, ataques de força bruta e utilização direta da conta privilegiada root.

### 3.3. Configuração do firewall com UFW

O firewall é um mecanismo de segurança responsável por controlar o tráfego de rede, permitindo ou bloqueando conexões conforme regras previamente estabelecidas.

Neste laboratório, foi utilizado o UFW (*Uncomplicated Firewall*), uma ferramenta que simplifica a administração das regras de firewall no Linux.

A configuração adotada seguiu a política de menor exposição: todas as conexões de entrada foram bloqueadas por padrão, liberando somente o SSH, necessário para administrar a máquina virtual remotamente. As conexões de saída permaneceram permitidas para possibilitar atualizações e comunicação com serviços externos.

As principais configurações foram:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
```

Após a ativação, o estado do firewall foi verificado com `sudo ufw status verbose`.

O resultado confirmou:

- Firewall ativo.
- Política padrão de bloqueio para conexões de entrada.
- Política padrão de permissão para conexões de saída.
- Porta TCP 22 liberada para SSH.
- Regras correspondentes aplicadas tanto para IPv4 quanto para IPv6.

A adoção dessa configuração reduz a exposição do servidor, pois impede que serviços não autorizados recebam conexões externas.

#### Diferenças entre UFW, iptables e nftables

Embora estejam relacionados à filtragem de tráfego de rede, esses recursos possuem funções e níveis de abstração diferentes:

- **UFW:** ferramenta de administração simplificada, que permite configurar regras de firewall com comandos mais acessíveis.
- **iptables:** ferramenta tradicional utilizada para configurar regras de filtragem e manipulação de pacotes.
- **nftables:** estrutura mais moderna do kernel Linux para filtragem de pacotes, que oferece uma abordagem unificada e substitui gradualmente o uso tradicional do iptables.

O UFW funciona como uma camada de gerenciamento de regras, utilizando mecanismos de filtragem disponíveis no sistema. Portanto, não deve ser entendido como um substituto independente do mecanismo de firewall do kernel.

### 3.4. Proteção contra tentativas repetidas de autenticação com Fail2ban

O Fail2ban é uma ferramenta utilizada para monitorar registros de eventos do sistema e identificar comportamentos suspeitos, especialmente tentativas repetidas de autenticação.

Quando determinado endereço IP ultrapassa o limite de tentativas configurado, o Fail2ban pode aplicar uma regra temporária de bloqueio, reduzindo a possibilidade de ataques de força bruta.

Inicialmente, foi verificado que o Fail2ban estava instalado, mas seu serviço não estava em execução. O serviço foi habilitado e iniciado, e posteriormente foi configurada uma política específica para o SSH no arquivo `/etc/fail2ban/jail.d/sshd.local`.

A configuração adotada foi:

```ini
[sshd]
enabled = true
port = ssh
backend = auto
maxretry = 3
findtime = 10m
bantime = 1h
```

Os parâmetros significam:

- **enabled:** ativa a proteção para o serviço SSH.
- **port:** identifica a porta utilizada pelo SSH.
- **backend:** define o mecanismo de monitoramento dos registros.
- **maxretry = 3:** estabelece três tentativas como limite.
- **findtime = 10m:** determina a janela de dez minutos para contabilizar as tentativas.
- **bantime = 1h:** define o bloqueio temporário por uma hora.

A configuração foi validada com `fail2ban-client -t`, e o serviço foi reiniciado para aplicar as alterações.

A consulta do estado da ferramenta confirmou que a cadeia de proteção `sshd` estava ativa e que os parâmetros configurados estavam sendo reconhecidos.

Não foram realizadas tentativas deliberadas de bloqueio do próprio endereço administrativo, evitando comprometer o acesso remoto durante a atividade.

### 3.5. Atualizações automáticas de segurança

Manter o sistema operacional atualizado é uma das práticas fundamentais de segurança. Atualizações corrigem falhas identificadas em pacotes, bibliotecas e componentes do sistema, reduzindo a exposição a vulnerabilidades conhecidas.

Para automatizar esse processo, foi verificada a instalação e configuração do pacote `unattended-upgrades`.

O arquivo `/etc/apt/apt.conf.d/20auto-upgrades` apresentou as seguintes diretivas:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Essas configurações determinam a atualização periódica das listas de pacotes e a execução automática das atualizações permitidas pelo mecanismo.

No arquivo `/etc/apt/apt.conf.d/50unattended-upgrades`, foi verificada a autorização das origens de atualizações de segurança do Ubuntu, incluindo as origens correspondentes ao mecanismo ESM.

Também foi observado que a configuração de reinicialização automática não estava explicitamente habilitada.

Durante a manutenção, foram identificadas atualizações pendentes. A operação de atualização foi acompanhada e concluída, seguida da verificação da integridade do gerenciador de pacotes por meio dos comandos `apt-get check` e `dpkg --audit`.

Como o sistema indicou a necessidade de reinicialização após a instalação das atualizações, a máquina virtual foi reiniciada. Posteriormente, foi confirmado o carregamento do kernel atualizado.

Essa etapa contribui para reduzir o período em que o servidor permanece exposto a falhas já corrigidas pelos mantenedores do sistema operacional.

### 3.6. Aplicação do princípio do menor privilégio

O princípio do menor privilégio determina que cada usuário deve possuir somente as permissões necessárias para executar suas atividades, evitando a concessão de privilégios administrativos sem necessidade.

Para demonstrar esse princípio, foi criado o usuário `analista` e o grupo `dados-restritos`.

O usuário foi associado ao grupo, sem receber permissões administrativas. Em seguida, foi criado o diretório `/srv/dados-restritos`, com proprietário `root` e grupo `dados-restritos`.

As permissões foram configuradas com:

```bash
sudo chown root:dados-restritos /srv/dados-restritos
sudo chmod 2770 /srv/dados-restritos
```

A permissão `2770` possui a seguinte interpretação:

- O proprietário (`root`) possui leitura, escrita e execução.
- Os integrantes do grupo `dados-restritos` possuem leitura, escrita e execução.
- Outros usuários não possuem permissões sobre o diretório.
- O bit SGID, representado pelo número 2, faz com que novos arquivos e diretórios herdem o grupo associado ao diretório pai.

A configuração foi confirmada pelo resultado:

```text
drwxrws--- root dados-restritos /srv/dados-restritos
```

Em seguida, foi testada a criação de um arquivo pelo usuário `analista`:

```bash
sudo -u analista touch /srv/dados-restritos/teste.txt
```

A operação foi concluída com sucesso. A verificação posterior demonstrou que o arquivo foi criado com o proprietário `analista` e o grupo `dados-restritos`:

```text
-rw-rw-r-- 664 analista:dados-restritos /srv/dados-restritos/teste.txt
```

Também foi verificado que o usuário `analista` não possuía autorização para executar comandos com `sudo`.

O teste demonstrou que o usuário comum consegue realizar operações dentro do diretório autorizado, mas não recebe privilégios administrativos. Além disso, usuários externos ao grupo não conseguem acessar o diretório, devido às permissões aplicadas no diretório pai.

Essa configuração exemplifica a separação de responsabilidades e a restrição de acesso aos recursos do servidor.

## 4. Auditoria de segurança com Lynis

Para avaliar a postura de segurança do sistema, foi utilizada a ferramenta Lynis, versão 3.0.7.

O Lynis realiza verificações de segurança em sistemas Linux, identificando configurações inadequadas, possíveis vulnerabilidades e oportunidades de melhoria. Entre os aspectos avaliados estão autenticação, firewall, serviços, permissões de arquivos, atualizações e configurações do kernel.

A ferramenta foi executada inicialmente, antes das principais alterações, e novamente após a implementação das medidas de hardening.

### 4.1. Resultado da auditoria inicial

A primeira execução apresentou os seguintes indicadores:

| Indicador | Resultado |
|---|---:|
| Hardening Index | 59 |
| Testes realizados | 254 |
| Warnings | 2 |
| Suggestions | 50 |

Os dois avisos identificados estavam relacionados a:

1. **PKGS-7392:** presença de um ou mais pacotes vulneráveis ou pendentes de atualização.
2. **FIRE-4512:** módulos de iptables carregados, mas sem regras ativas identificadas pelo teste.

Além dos avisos, foram apresentadas recomendações relacionadas ao fortalecimento do SSH, instalação do Fail2ban, atualização de pacotes, auditoria de eventos, permissões de arquivos e outras configurações de segurança.

Os relatórios iniciais foram preservados para permitir a comparação com a auditoria posterior.

### 4.2. Resultado da auditoria final

Após a implementação das medidas, foi executada uma nova auditoria. O resultado apresentou:

| Indicador | Resultado |
|---|---:|
| Hardening Index | 67 |
| Testes realizados | 255 |
| Warnings | 0 |
| Suggestions | 49 |

A mensagem final do Lynis foi: `Great, no warnings`.

O resultado demonstra que os dois avisos identificados inicialmente deixaram de ser apresentados e que o índice de hardening aumentou oito pontos.

### 4.3. Comparação dos resultados

| Indicador | Auditoria inicial | Auditoria final | Variação |
|---|---:|---:|---:|
| Hardening Index | 59 | 67 | +8 |
| Testes realizados | 254 | 255 | +1 |
| Warnings | 2 | 0 | -2 |
| Suggestions | 50 | 49 | -1 |

O índice passou de 59 para 67 pontos, representando um aumento de aproximadamente 13,6% em relação ao valor inicial.

A ausência de avisos na auditoria final indica uma melhoria nos aspectos verificados pelo Lynis. Entretanto, permaneceram 49 sugestões, demonstrando que ainda existem oportunidades de aprimoramento.

Entre as recomendações restantes, destacam-se:

- Ajustes adicionais nas configurações do SSH.
- Revisão de regras de firewall.
- Fortalecimento das políticas de senhas por meio do PAM.
- Implementação de auditoria detalhada de eventos com auditd.
- Utilização de ferramentas de monitoramento da integridade de arquivos.
- Avaliação de mecanismos de detecção de malware.
- Revisão das permissões de determinados arquivos e configurações do kernel.

Nem todas essas recomendações são obrigatórias ou adequadas a qualquer ambiente. Algumas dependem dos requisitos operacionais, da infraestrutura disponível e do nível de proteção desejado.

Portanto, a quantidade de sugestões não deve ser interpretada isoladamente como uma medida de insegurança. Cada recomendação deve ser analisada considerando sua aplicabilidade e seu benefício para o ambiente.

## 5. Fundamentação teórica dos mecanismos utilizados

### 5.1. Autenticação por chave SSH versus autenticação por senha

A autenticação por senha depende do conhecimento de uma credencial secreta. Embora possa ser protegida por uma conexão criptografada, está sujeita a tentativas de adivinhação, reutilização de senhas e ataques de força bruta.

A autenticação por chave SSH utiliza um par de chaves criptográficas: uma chave privada, mantida pelo usuário, e uma chave pública, armazenada no servidor.

Durante a autenticação, o servidor verifica se o cliente possui a chave privada correspondente à chave pública autorizada, sem que a chave privada precise ser transmitida.

Essa abordagem reduz a dependência de senhas e oferece uma alternativa mais robusta para a administração remota.

### 5.2. Funcionamento do Fail2ban

O Fail2ban monitora arquivos de log em busca de padrões associados a tentativas suspeitas de acesso. Quando um endereço IP ultrapassa o limite de falhas definido, a ferramenta aplica uma ação de bloqueio temporário.

Esse mecanismo não substitui a autenticação segura ou o firewall, mas complementa essas medidas, dificultando ataques automatizados de força bruta.

### 5.3. Importância das atualizações automáticas

Vulnerabilidades são frequentemente descobertas em componentes de sistemas operacionais e aplicações. Os mantenedores disponibilizam atualizações para corrigir essas falhas.

O mecanismo `unattended-upgrades` automatiza a instalação das atualizações autorizadas, especialmente as de segurança, reduzindo a dependência de intervenções manuais frequentes.

Apesar disso, a automação deve ser acompanhada por monitoramento e planejamento de manutenção, pois determinadas atualizações podem exigir reinicializações ou verificações de compatibilidade.

### 5.4. Princípio do menor privilégio

O princípio do menor privilégio estabelece que usuários, processos e serviços devem receber somente as permissões indispensáveis às suas funções.

Sua aplicação reduz os impactos de uma conta comprometida, pois limita os recursos que um invasor poderia acessar ou modificar.

No laboratório, esse princípio foi demonstrado por meio da criação de um usuário sem privilégios administrativos e de um diretório acessível somente ao proprietário e ao grupo autorizado.

### 5.5. Auditoria de segurança e utilização do Lynis

A auditoria de segurança permite avaliar a configuração de um sistema, identificar possíveis fragilidades e orientar ações corretivas.

O Lynis automatiza parte dessa análise, realizando testes em diferentes áreas do sistema operacional e apresentando avisos e sugestões.

O Hardening Index é um indicador produzido pela ferramenta com base nos testes realizados. Ele auxilia na comparação da postura de segurança entre auditorias, mas não representa uma garantia absoluta de segurança nem uma porcentagem direta de proteção contra ataques.

Por isso, seus resultados devem ser interpretados em conjunto com a análise técnica das configurações e dos requisitos do ambiente.

### 5.6. PAM e políticas de autenticação

O PAM (*Pluggable Authentication Modules*) é uma estrutura do Linux que permite configurar mecanismos de autenticação e controle de acesso para diferentes serviços.

Por meio de módulos específicos, é possível implementar políticas como exigência de senhas mais fortes, restrições de tentativas de autenticação e regras de validade de credenciais.

Embora o PAM não tenha sido configurado diretamente nesta atividade, suas funcionalidades aparecem entre as recomendações do Lynis, representando uma possibilidade de aprimoramento futuro da política de autenticação.

## 6. Considerações finais

A atividade permitiu aplicar, em um ambiente Linux virtualizado, diferentes práticas de hardening voltadas à redução da superfície de ataque, ao controle de acesso e à manutenção da segurança do servidor.

A remoção de componentes considerados desnecessários, o fortalecimento da autenticação SSH, a configuração do firewall UFW, a ativação do Fail2ban, a implementação de atualizações automáticas e a aplicação do princípio do menor privilégio contribuíram para estabelecer uma configuração mais restritiva e controlada.

A comparação das auditorias realizadas com o Lynis 3.0.7 demonstrou uma evolução do índice de hardening de 59 para 67 pontos, além da redução de dois avisos para nenhum aviso identificado na avaliação final.

Apesar dos resultados positivos, as 49 sugestões restantes demonstram que o hardening é um processo contínuo. A segurança de um servidor não depende de uma única ferramenta ou configuração, mas da combinação de controles técnicos, monitoramento, atualização e revisão periódica.

Conclui-se que os procedimentos executados fortaleceram a configuração do servidor e proporcionaram experiência prática com mecanismos essenciais de administração segura de sistemas Linux.