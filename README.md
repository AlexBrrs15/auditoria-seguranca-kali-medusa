 HEAD
# Auditoria de Segurança com Kali Linux e Medusa

## 1. Apresentação

Este projeto apresenta uma atividade prática de auditoria de segurança utilizando Kali Linux, Medusa e Nmap, em conjunto com o ambiente vulnerável Metasploitable 2 e a aplicação DVWA.

A atividade teve como finalidade compreender o funcionamento de tentativas automatizadas de autenticação, identificar possíveis fragilidades em serviços de rede e estudar medidas de prevenção contra ataques de força bruta.

Os testes foram realizados em um laboratório virtual controlado, utilizando máquinas virtuais configuradas no Oracle VirtualBox.

## 2. Objetivos

- Compreender o funcionamento dos ataques de força bruta.
- Conhecer as ferramentas Kali Linux, Nmap e Medusa.
- Analisar serviços FTP, HTTP e SMB.
- Identificar possíveis fragilidades nos mecanismos de autenticação.
- Propor medidas preventivas.
- Documentar os procedimentos e resultados obtidos.

## 3. Ambiente utilizado

| Recurso | Descrição |
|---|---|
| Virtualização | Oracle VirtualBox |
| Sistema de auditoria | Kali Linux |
| Ambiente vulnerável | Metasploitable 2 |
| Aplicação web | DVWA |
| Reconhecimento | Nmap |
| Testes de autenticação | Medusa |
| Rede virtual | Host-only |

### 3.1 Endereçamento IP

- Kali Linux: `192.168.56.102`
- Metasploitable 2: `192.168.56.101`

A comunicação entre as máquinas foi verificada por meio do comando ping, apresentando quatro pacotes enviados e quatro recebidos, sem perda de pacotes.

## 4. Desenvolvimento

### 4.1 Configuração do laboratório

Foram configuradas duas máquinas virtuais no Oracle VirtualBox, utilizando uma rede Host-only para permitir a comunicação em ambiente isolado.

### 4.2 Reconhecimento dos serviços

Foi utilizado o Nmap para identificar os serviços disponíveis no Metasploitable 2, incluindo FTP, SSH, HTTP e SMB.

### 4.3 Análise do serviço FTP

Foi realizado um teste controlado de autenticação no serviço FTP utilizando a ferramenta Medusa e listas de credenciais de laboratório.

Os resultados foram analisados para compreender o comportamento do serviço diante de tentativas automatizadas de autenticação.

### 4.4 Análise da aplicação DVWA

Foi utilizada a aplicação DVWA para observar o funcionamento de um formulário de autenticação web.

As ferramentas de desenvolvedor do navegador permitiram observar requisições HTTP, incluindo o método POST e as respostas do servidor.

Também foram realizados testes automatizados, cujos resultados necessitaram de validação independente.

### 4.5 Análise do serviço SMB

Foram realizados testes controlados no serviço SMB, envolvendo a identificação de contas e a análise dos compartilhamentos disponibilizados pelo servidor.

## 5. Resultados e discussão

A atividade permitiu observar o funcionamento de diferentes serviços de rede e mecanismos de autenticação.

Os testes demonstraram a importância de avaliar a segurança das credenciais, o controle de acesso e a exposição de serviços.

Também foi possível compreender a comunicação entre máquinas virtuais e a utilização de ferramentas de auditoria para análise de ambientes vulneráveis.

Os resultados automatizados foram considerados em conjunto com as verificações independentes, evitando classificar respostas inconclusivas como autenticações válidas.

## 6. Medidas preventivas

- Utilizar senhas fortes e exclusivas.
- Evitar credenciais padrão.
- Implementar limitação de tentativas de autenticação.
- Adotar autenticação multifator.
- Restringir o acesso aos serviços de rede.
- Desabilitar serviços desnecessários.
- Monitorar registros de autenticação.
- Manter sistemas e aplicações atualizados.

## 7. Conclusão

O desenvolvimento deste projeto proporcionou conhecimentos práticos sobre auditoria de segurança, reconhecimento de serviços e análise de mecanismos de autenticação.

A utilização do Kali Linux, Nmap e Medusa permitiu compreender diferentes aspectos relacionados à segurança de redes e aplicações web.

Além disso, a atividade reforçou a importância de medidas preventivas para reduzir os riscos de acessos não autorizados.

## 8. Referências

- KALI LINUX. Site oficial. Disponível em: https://www.kali.org/.
- MEDUSA. Documentação oficial. Disponível em: http://www.foofus.net/jmk/medusa/medusa.html.
- NMAP. Documentação oficial. Disponível em: https://nmap.org/book/.
- DVWA. Damn Vulnerable Web Application. Disponível em: http://www.dvwa.co.uk/.
=======
# auditoria-seguranca-kali-medusa
 c19e27dcd96349a1f7e99dafe527312207590869
