# Estudo de Caso e Simulação Educacional: Ransomware e Keylogger em Python

> **Aviso Educacional e de Segurança:** Este projeto tem finalidade exclusivamente didática e defensiva, desenvolvido para estudo em ambiente controlado e isolado (como uma máquina virtual sem exposição indevida à rede). Não execute scripts de simulação fora de ambientes de teste autorizados ou em sistemas de produção.

**"Criei este projeto como parte da minha jornada de estudos para entender a fundo como funcionam ameaças como Ransomware e Keylogger. Meu objetivo aqui foi simular esses comportamentos em um ambiente 100% controlado para, principalmente, dominar as estratégias de defesa e proteção necessárias para blindar sistemas no mundo real."**

## 1. Visão Geral do Projeto

Este trabalho reúne a análise conceitual, a estrutura de simulação segura e as estratégias de defesa para duas ameaças digitais clássicas: **Ransomware** e **Keylogger**.

* **Ransomware:** foca na restrição de acesso aos dados por meio de criptografia, afetando principalmente a **Disponibilidade** e a **Integridade** das informações.
* **Keylogger:** foca na captura de eventos de entrada do teclado, afetando principalmente a **Confidencialidade** de credenciais e mensagens.

## 2. Ransomware Simulado (Conceito, Fluxo e Reversibilidade)

Em um laboratório controlado, a simulação de ransomware ilustra como arquivos de teste podem ser cifrados, como uma nota informativa é gerada e como a recuperação ocorre a partir de uma chave autorizada ou de cópia de segurança.

1. **Criação de Arquivos de Teste:** geração de arquivos fictícios restritos a uma pasta isolada de laboratório (por exemplo, pasta_teste/).
2. **Cifragem e Decifragem com Fernet:** a biblioteca cryptography.fernet aplica criptografia simétrica autenticada para transformar o conteúdo dos arquivos de teste em formato cifrado e, em seguida, reverte o processo com a chave gerada no laboratório.
3. **Mensagem Educativa de "Resgate":** geração de um arquivo de texto dentro da pasta de teste explicando o bloqueio de acesso, os riscos da perda de disponibilidade e o procedimento legítimo de recuperação no ambiente didático.

## 3. Keylogger Simulado (Conceito, Captura e Exfiltração)

A simulação de keylogger em ambiente controlado demonstra como eventos de teclado são interceptados e registrados em arquivo de texto, além de abordar os conceitos de furtividade e exfiltração de dados.

1. **Captura em Arquivo .txt:** bibliotecas como pynput registram eventos de pressionamento de teclas durante uma sessão de teste controlada, gravando as entradas em um arquivo .txt no ambiente do laboratório.
2. **Furtividade (Conceito):** em softwares maliciosos reais, ocorre a tentativa de ocultar janelas ou rodar em segundo plano; na perspectiva defensiva, o foco está em identificar processos anômalos e permissões de entrada.
3. **Envio Automático por E-mail (smtplib):** o módulo smtplib do Python ilustra o envio de mensagens via SMTP. Na análise de segurança, esse fluxo representa a **exfiltração** dos dados capturados e exige monitoramento de rede.

## 4. Defesa e Prevenção no Mundo Real

| Camada / Medida | Como Ajuda na Defesa |
 **Antivírus / EDR** | Detecta assinaturas conhecidas e comportamentos suspeitos (como alterações rápidas de arquivos ou monitoramento de entrada) e bloqueia processos maliciosos. 
 **Firewall** | Controla o tráfego de rede de entrada e saída, ajudando a bloquear conexões de saída não autorizadas (como envios SMTP indevidos de estações comuns). 
 **Sandboxing e VMs** | Isola arquivos ou programas em análise para observar comportamentos sem comprometer o sistema principal. 
 **Backups e MFA** | Backups fora do ambiente principal permitem restaurar dados após um incidente; a autenticação multifator reduz o impacto de credenciais expostas. 
 **Conscientização do Usuário** | Reduz falhas humanas comuns, como abrir anexos suspeitos, clicar em links de *phishing* ou instalar programas de fontes não confiáveis. 


**Principais Aprendizados**

Compreensão prática do impacto de ransomware (disponibilidade/integridade) e keylogger (confidencialidade).

Importância de testar comportamentos de malware apenas em ambientes isolados e controlados.

Aplicação de defesa em profundidade combinando controles técnicos (firewall, antivírus/EDR, backups, MFA) e conscientização do usuário.
