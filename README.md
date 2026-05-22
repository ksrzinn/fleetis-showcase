# Fleetis

> ERP multi-tenant para empresas de transporte de carga.
> Gestão completa de operação, frota, financeiro e faturamento.

![Dashboard Preview](screenshots/dashboard.png)

🔗 **Demo ao vivo**: https://demo.fleetis.app
   Login: `demo@fleetis.app` / Senha: `demo1234`

🎥 **Vídeo (3 min)**: [link do Loom]

---

## ⚠️ Sobre este repositório

Este repositório é um **showcase** do projeto Fleetis. O código-fonte é
privado por se tratar de um produto comercial em desenvolvimento. Aqui
você encontra screenshots, documentação de arquitetura e link para demo
funcional. Estou aberto a compartilhar acesso ao código sob NDA em
processos seletivos.

---

## O que o Fleetis resolve

Transportadoras de pequeno e médio porte gerenciam operação, financeiro
e frota em planilhas e sistemas desconectados. Fleetis unifica isso:

- 🚛 **Operação de fretes** com máquina de estados completa
- 💰 **Geração automática de contas a receber** ao concluir frete
- 🛢️ **Controle de custos da frota** (combustível + manutenção por veículo)
- 🏢 **Multi-tenant** — múltiplas empresas no mesmo banco com isolamento total
- 💵 **Precificação flexível** — tabelas de frete fixas ou por km, por cliente
- 📊 **Dashboard financeiro** por período e por veículo

## Stack

| Camada | Tecnologias |
|--------|-------------|
| Backend | Laravel 11, PHP 8.3 |
| Frontend | Vue 3, Inertia.js, TailwindCSS |
| Banco | PostgreSQL 16 |
| Infra | VPS Linux, Nginx, Supervisor, Let's Encrypt |

## Decisões técnicas relevantes

### Multi-tenancy via global scopes
Isolamento por empresa aplicado automaticamente em todos os models via
`BelongsToTenant` trait + global scope. Garante que nenhuma query "vaza"
dados entre empresas, mesmo se o desenvolvedor esquecer de filtrar.

### Máquina de estados em fretes
Ciclo de vida do frete (`ToStart → InRoute → AwaitingPayment → Finished`)
implementado como state machine explícita. Transições disparam side effects
controlados — exemplo: ao entrar em `AwaitingPayment`, gera Receivable
automaticamente com cliente, valor e prazo da tabela de frete vinculada.

### Modelo financeiro integrado
Contas a receber, contas a pagar (com parcelamento), despesas categorizadas,
abastecimentos e manutenções consolidam-se no mesmo dashboard, com filtro
por veículo permitindo análise de margem por ativo.

## Screenshots

### Dashboard financeiro
![Dashboard](screenshots/dashboard.png)

### Lista de fretes com filtro de status
![Fretes](screenshots/fretes.png)

### Cadastro de veículo com histórico de abastecimentos
![Veículo](screenshots/veiculo.png)

### Tabela de frete por cliente
![Tabela de Frete](screenshots/tabela-frete.png)

## Roadmap

- [x] Módulos Fleet, Commercial, Operations, Finance
- [x] Dashboard financeiro
- [x] Multi-tenant
- [ ] Integração com NF-e (Nota Fiscal Eletrônica)
- [ ] App mobile para motorista (registro de despesas em rota)
- [ ] Relatórios fiscais (DACTE, MDF-e)
- [ ] Integração bancária via Open Finance

## Contato

Arthur França — franca.arth@gmail.com
[LinkedIn](https://linkedin.com/in/francaarth)
