# 🛡️ Simulação de Ataques de Força Bruta com Kali Linux e Medusa

> **Desafio de Projeto - DIO**  
> Implementação, documentação e análise de cenários práticos de ataque de força bruta e *password spraying* em ambiente controlado, utilizando **Kali Linux**, **Medusa**, **Metasploitable 2** e **DVWA**, com foco em validação de acessos e medidas de mitigação.

---

## ⚠️ Aviso Legal / Disclaimer

Este projeto foi desenvolvido **exclusivamente para fins educacionais e de estudo em cibersegurança**. Todos os testes, comandos e técnicas documentados aqui foram executados em um **ambiente de laboratório isolado (rede *Host-Only* no VirtualBox)** contendo máquinas intencionalmente vulneráveis.  
Nunca utilize essas ferramentas ou técnicas contra sistemas, redes ou contas sem autorização prévia e explícita do proprietário.

---

## 🎯 Objetivos do Desafio

- Compreender o funcionamento de ataques de força bruta em diferentes serviços (**FTP**, **Web/HTTP** e **SMB**).
- Configurar um laboratório seguro e isolado utilizando **Oracle VirtualBox**.
- Utilizar o **Kali Linux** e a ferramenta **Medusa** (além de ferramentas auxiliares como **Nmap** e **Enum4linux**) em auditorias de segurança.
- Validar credenciais descobertas e documentar evidências técnicas.
- Propor medidas práticas de defesa e mitigação contra ataques de força bruta.

---

## 🧰 Ferramentas e Ambiente de Laboratório

### Softwares e Máquinas Virtuais
| Componente | Função | Configuração de Rede |
| :--- | :--- | :--- |
| **Oracle VirtualBox** | Hipervisor para gerenciamento das VMs | Rede Interna / *Host-Only* |
| **Kali Linux** | Máquina atacante | IP: `192.168.56.X` *(substitua pelo seu)* |
| **Metasploitable 2** | Alvo intencionalmente vulnerável (FTP, SMB, Web) | IP: `192.168.56.Y` *(substitua pelo seu)* |
| **DVWA** | Aplicação web vulnerável (hospedada no Metasploitable ou container) | `http://192.168.56.Y/dvwa/` |

### Estrutura do Repositório
```text
├── images/          # Capturas de tela das etapas e evidências
├── wordlists/       # Wordlists simples utilizadas nos testes
│   ├── users.txt
│   └── passwords.txt
└── README.md        # Documentação principal do projeto
