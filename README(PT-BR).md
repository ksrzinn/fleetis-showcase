# Fleetis

[English](README.md) | **Português**

> SaaS multi-tenant de gestão de frota e fretes, feito para transportadoras brasileiras.

![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![Inertia](https://img.shields.io/badge/Inertia.js-9553E9?logo=inertia&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

Uma transportadora costuma rodar em três planilhas desconectadas e na memória do dono: frete num arquivo, financeiro noutro, a frota na cabeça de alguém. **O Fleetis junta tudo num sistema só** — frota, operação comercial e financeiro, com controle de acesso de verdade por cargo.

> **Este é um repositório showcase.** O produto está em desenvolvimento ativo e o código-fonte é privado, então este repo documenta a arquitetura e as decisões de engenharia por trás dele, e não o código em si. Tem uma demo aberta logo abaixo — o jeito mais rápido de entender é entrar e clicar.

---

## 🔗 Demo

**[demo.fleetis.com.br](https://demo.fleetis.com.br)** &nbsp;<!-- TODO: trocar pela URL real da demo -->

Três logins seedados, **um por cargo** — entra com cada um pra ver as permissões mudando em tempo real. Isso é o RBAC funcionando, não um mockup:

| Cargo | Email | Senha | O que pode fazer |
|-------|-------|-------|------------------|
| **Admin** | `admin@demo.com` | `password` | Tudo |
| **Operador** | `operador@demo.com` | `password` | Frota, motoristas, clientes e fretes |
| **Financeiro** | `financeiro@demo.com` | `password` | Financeiro, relatórios e dashboard |

*Os dados da demo são resetados periodicamente, então pode criar, editar e bagunçar à vontade.*

---

## 📸 Screenshots

<!-- TODO: substituir pelos prints reais. Sugestão: dashboard, lista de fretes, contas a receber, e a mesma tela vista por dois cargos diferentes (prova visual do RBAC). -->

| Dashboard | Gestão de fretes |
|-----------|------------------|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Fretes](docs/screenshots/freights.png) |

| Contas a receber | Relatório de lucro por veículo |
|------------------|--------------------------------|
| ![Contas a receber](docs/screenshots/receivables.png) | ![Relatório](docs/screenshots/report.png) |

---

## O que faz

**🚚 Operação** — Cadastro de frota e motoristas, clientes com tabelas de frete (valor fixo ou por km) e gestão completa de fretes com workflow de status, do orçamento à entrega.

**💰 Financeiro** — Contas a receber e a pagar (incluindo recorrentes), baixa de pagamentos, despesas, abastecimentos, manutenções e folha de pagamento dos motoristas. As contas a receber são criadas automaticamente conforme o frete avança no seu ciclo de vida.

**📊 Gestão** — Dashboard financeiro com receita, despesa e combustível por período; relatório de custo e lucro por veículo; e controle de acesso por cargo, pra cada pessoa ver e fazer só o que o trabalho dela exige.

---

## Destaques técnicos

As partes de que mais me orgulho, e o motivo de isso existir como showcase:

- **Multi-tenancy de verdade, com defesa em camadas.** Isolar os dados de cada empresa não é só `where company_id = ?`. Além do escopo na aplicação, coloquei **Row-Level Security no PostgreSQL** como segunda camada — se o código da aplicação falhar em algum momento, o próprio banco se recusa a devolver as linhas de outro tenant.

- **RBAC aplicado na camada de policy, não na UI.** A autorização checa duas coisas juntas: a *permissão* (`$user->can('clients.view')`) **e** a *posse do tenant* (`belongsToTenant()`). Os conjuntos de permissão por cargo (Admin / Operador / Financeiro) são definidos e sincronizados por uma action de seeding dedicada — cargo é configuração, não um monte de `if` espalhado.

- **O ciclo de vida do frete é uma máquina de estados explícita.** `ToStart → InRoute → AwaitingPayment → Finished`, com efeitos colaterais (como a criação da conta a receber) atrelados às transições, e não disparados de qualquer jeito a partir dos controllers. Os estados governam o que o resto do sistema pode fazer com um frete.

- **Auditei a própria aplicação e endureci o que achei.** Rate limiting na autenticação, sanitização de inputs onde dado não confiável chegava ao banco, fechamento de acesso cross-tenant a objetos (IDOR) e headers de segurança na camada do Nginx.

- **Containerizado, em produção de verdade.** Stacks Docker separadas pra produção, demo e testes; Nginx como reverse proxy com TLS gerenciado pelo Certbot. Botar isso em prod me ensinou mais que qualquer tutorial — teste verde não garante produção funcionando, e bug de verdade se resolve achando a causa raiz, não remendando o sintoma.

---

## Stack

**Backend:** Laravel 11 · PHP · PostgreSQL (com Row-Level Security)
**Frontend:** Vue 3 · Inertia.js
**Infra:** Docker · Nginx · Certbot/Let's Encrypt

---

## Por que o código é privado

O Fleetis é um produto que estou construindo ativamente, mirando um mercado real ao qual tenho acesso direto pelo setor de transporte. Manter o código privado é uma decisão de produto, não de portfólio — este repositório existe pra documentar a engenharia por trás dele. Tenho prazer em fazer um walkthrough do código numa entrevista.

---

## Sobre

Feito e mantido pelo **Arthur** — desenvolvedor full-stack com background em logística (rastreamento de rotas e documentos fiscais como CT-e / MDF-e), caminhando de júnior pra pleno. O Fleetis é onde eu assumo a coisa inteira de ponta a ponta: modelagem do domínio, arquitetura multi-tenant, segurança e deploy.

- GitHub: [@ksrzinn](https://github.com/ksrzinn)
- LinkedIn: <!-- TODO: seu link -->

Feedback é muito bem-vindo — abre uma issue ou me chama.
