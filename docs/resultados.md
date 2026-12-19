# Resultados e Discussão

## 1. Configuração e conectividade

As máquinas virtuais Kali Linux e Metasploitable 2 foram configuradas em uma rede Host-only.

A comunicação foi validada por meio de um teste de conectividade, com quatro pacotes enviados e quatro recebidos, sem perda.

**Evidência:** `images/04-conectividade-ping.png`

## 2. Reconhecimento de serviços

O reconhecimento realizado com o Nmap permitiu identificar serviços disponibilizados pelo Metasploitable 2, incluindo FTP, SSH, HTTP e SMB.

**Evidência:** `images/05-reconhecimento-nmap.png`

## 3. Análise do serviço FTP

Foi realizada uma atividade controlada de análise de autenticação no serviço FTP. Os resultados da ferramenta foram observados e registrados, considerando a necessidade de validação independente das respostas automatizadas.

Não foram consideradas confirmações de acesso as mensagens que não puderam ser verificadas de forma independente.

**Evidências:** 
- `images/06-teste-ftp.png`
- `images/07-resultado-ftp.png`

## 4. Análise da aplicação DVWA

A aplicação DVWA permitiu observar o funcionamento de um formulário de autenticação web. Por meio das ferramentas de desenvolvedor do navegador, foram identificadas requisições HTTP, incluindo o método POST e as respostas do servidor.

**Evidências:**
- `images/08-dvwa-login.png`
- `images/09-teste-http.png`

## 5. Análise do serviço SMB

Foi realizada uma análise controlada do serviço SMB, considerando informações sobre contas e compartilhamentos disponibilizados no ambiente de laboratório.

Os registros foram utilizados para compreender a importância do controle de acesso e da configuração segura dos serviços de rede.

**Evidência:** `images/10-teste-smb.png`

## 6. Discussão geral

A prática demonstrou a importância de verificar a exposição dos serviços, analisar os mecanismos de autenticação e interpretar corretamente os resultados apresentados pelas ferramentas.

Também reforçou que respostas automatizadas precisam ser avaliadas com cuidado, pois mensagens de ferramentas isoladamente não comprovam que uma autenticação foi realizada com sucesso.