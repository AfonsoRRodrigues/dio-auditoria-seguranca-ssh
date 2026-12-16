# Auditoria de Segurança SSH e Monitoramento com Kali Linux

## 1. Sobre o projeto

Projeto prático desenvolvido como atividade de cibersegurança da DIO, utilizando Kali Linux para analisar e monitorar conexões SSH em um ambiente de laboratório próprio.

Devido às limitações de hardware para executar máquinas virtuais, foi realizada uma adaptação do laboratório utilizando um dispositivo Android com Termux e serviço OpenSSH.

O foco foi estudar autenticação segura, identificação de serviços, análise de logs e criação de um script para detectar tentativas de autenticação suspeitas.

## 2. Objetivos

- Identificar um serviço SSH ativo na rede local.
- Verificar a porta de comunicação do serviço.
- Testar autenticação SSH.
- Configurar autenticação por chave pública.
- Desabilitar autenticação por senha.
- Coletar e analisar registros de conexão.
- Desenvolver um script Bash para monitoramento de eventos SSH.

## 3. Ambiente utilizado

| Componente | Descrição |
|---|---|
| Sistema de auditoria | Kali Linux |
| Dispositivo de laboratório | Motorola Moto G22 |
| Sistema do dispositivo | Android 12 |
| Terminal Android | Termux |
| Serviço | OpenSSH |
| Porta SSH | 8022 |
| Ferramentas | Nmap, Netcat, SSH, SCP, Bash e Logcat |
| Criptografia | Chave Ed25519 |

Também foi instalada a ferramenta Medusa 2.3 e identificado o módulo SSH. Entretanto, não foi executado ataque de força bruta.

## 4. Procedimentos realizados

### 4.1 Identificação do serviço

Foi realizada a verificação da porta TCP 8022, identificando o serviço SSH ativo no dispositivo de laboratório.

### 4.2 Teste de conectividade

Foi verificada a comunicação entre Kali Linux e Android por meio da rede local.

### 4.3 Autenticação SSH

Foi realizado acesso remoto utilizando SSH e verificada a rejeição de tentativa com usuário inexistente.

### 4.4 Configuração de chave pública

Foi criada uma chave Ed25519 no Kali Linux e instalada a chave pública no Termux.

O acesso por chave pública foi testado com sucesso.

### 4.5 Reforço da segurança

Foram verificadas as seguintes configurações do servidor SSH:

- PubkeyAuthentication: yes
- PasswordAuthentication: no
- KbdInteractiveAuthentication: no

A sintaxe da configuração foi validada com `sshd -t` e os parâmetros efetivos foram consultados com `sshd -T`.

### 4.6 Coleta de logs

Foram utilizados registros do Android por meio do Logcat para identificar eventos relacionados ao SSH.

Os registros foram transferidos para o Kali Linux utilizando SCP.

## 5. Script de monitoramento

Foi desenvolvido um script em Bash para analisar registros SSH e identificar:

- Acessos autorizados.
- Falhas de autenticação.
- Conexões encerradas.
- Endereços IP de origem.
- Alertas para cinco ou mais falhas de autenticação.

Também foi realizada uma simulação com registros fictícios contendo cinco falhas de autenticação provenientes de um IP de teste.

O script identificou o limite configurado e apresentou o alerta correspondente.

**Importante:** a simulação utilizou dados fictícios, sem realizar tentativas de força bruta contra o dispositivo.

## 6. Resultados obtidos

Na coleta de logs analisada, foram identificados:

| Evento | Resultado |
|---|---:|
| Autenticações por chave pública aceitas | 2 |
| Falhas de autenticação registradas | 0 |
| Conexões encerradas antes da autenticação | 1 |

O monitoramento também identificou corretamente o cenário simulado com cinco falhas de autenticação.

## 7. Medidas de segurança aplicadas

- Uso de autenticação por chave pública Ed25519.
- Desativação da autenticação por senha.
- Desativação da autenticação interativa por teclado.
- Verificação da configuração do servidor SSH.
- Monitoramento dos registros de conexão.

## 8. Limitações e adaptações

O projeto foi adaptado à disponibilidade de equipamentos do laboratório.

Não foram implantados os ambientes Metasploitable 2, DVWA ou SMB. Também não foram realizados testes de força bruta com Medusa, nem testes contra serviços FTP.

A atividade concentrou-se na auditoria defensiva do SSH, configuração de autenticação segura e monitoramento de logs.

Os resultados apresentados correspondem aos testes efetivamente realizados e à simulação identificada neste relatório.

## 9. Estrutura do projeto

```text
dio-auditoria-seguranca-ssh/
│
├── README.md
│
├── evidencias/
│   ├── relatorio-ssh.txt
│   ├── resultados-tecnicos.txt
│   └── capturas/
│
└── monitoramento/
    ├── monitor-ssh.sh
    ├── monitor-ssh-v2.sh
    ├── historico-ssh.txt
    └── teste-ssh.txt
```

## 10. Conclusão

A atividade permitiu aplicar conhecimentos de reconhecimento de serviços, administração SSH, autenticação por chave pública, análise de logs e automação com Bash.

O projeto demonstrou como medidas simples de configuração e monitoramento podem contribuir para aumentar a segurança de um serviço remoto.

**Projeto desenvolvido para fins educacionais, em ambiente próprio e autorizado.**
