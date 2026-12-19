# Metodologia

## 1. Tipo de atividade

A atividade foi desenvolvida como uma prática de auditoria de segurança em ambiente virtual controlado, com abordagem exploratória e finalidade educacional.

## 2. Ambiente de testes

Foram utilizadas duas máquinas virtuais no Oracle VirtualBox:

- **Kali Linux:** sistema utilizado para as atividades de análise.
- **Metasploitable 2:** ambiente vulnerável utilizado como alvo autorizado do laboratório.

A comunicação ocorreu por meio de uma rede virtual Host-only, com os seguintes endereços:

- Kali Linux: `192.168.56.102`
- Metasploitable 2: `192.168.56.101`

## 3. Etapas realizadas

### 3.1 Preparação do ambiente

Foram configuradas as máquinas virtuais e verificada a comunicação entre elas.

### 3.2 Reconhecimento

Foi utilizado o Nmap para identificar os serviços de rede disponibilizados pelo ambiente de laboratório.

### 3.3 Análise de autenticação

Foram estudados os mecanismos de autenticação dos serviços FTP, HTTP e SMB, utilizando a ferramenta Medusa em atividades controladas.

### 3.4 Análise da aplicação web

A aplicação DVWA foi utilizada para observar o funcionamento do formulário de autenticação e das requisições HTTP realizadas pelo navegador.

### 3.5 Registro e análise

As evidências foram organizadas em capturas de tela. Os resultados automatizados foram analisados com cautela e não foram considerados confirmações de autenticação sem validação independente.

## 4. Cuidados adotados

As atividades foram restritas ao laboratório virtual próprio, sem direcionamento a sistemas externos. Dados de autenticação devem ser ocultados antes da publicação das evidências.