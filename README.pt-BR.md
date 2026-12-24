# Fábio Gomes

**[fabiogomes95.github.io/portfolio](https://fabiogomes95.github.io/portfolio/)** · [LinkedIn](https://linkedin.com/in/fabiogsilva95) · [fabiogsilva@disroot.org](mailto:fabiogsilva@disroot.org)

[English](README.md) · Português

Desenvolvedor Python com foco em back-end, automação e sistemas internos. Mantenho em produção o sistema que um hospital municipal usa todos os dias na recepção, na gestão e no faturamento do SUS.

## Projetos em destaque

**[HMPCF Automation System](https://github.com/fabiogomes95/HMPCF-Automation-System)** · em produção

Recepção, painel gerencial e faturamento do SUS de um hospital municipal.

- Gera o arquivo BPA-I do faturamento, validado byte a byte contra o layout do DATASUS.
- Mostra os atendimentos em tempo real para a gestão.
- Registra toda escrita em auditoria e faz backup noturno criptografado, com restauração testada.

`FastAPI` `PostgreSQL` `React` `Firebird` `pytest`

**BarrioERP** · código privado, demonstração sob pedido

ERP multi-tenant para bares e restaurantes: mesas, comandas, cozinha, caixa e estoque.

- Isola os dados de cada estabelecimento no back-end.
- Define permissões por função (RBAC).
- Usa optimistic locking nas comandas, para edições simultâneas não corromperem valores.

`FastAPI` `SQLAlchemy` `PostgreSQL` `React` `TypeScript`

## Outros projetos

| Projeto | O que faz | Stack |
|---|---|---|
| [CoTrip](https://github.com/fabiogomes95/cotrip) ([ao vivo](https://cotrip-chi.vercel.app)) | Quadros compartilhados para planejar viagens em grupo | Next.js, Prisma, PostgreSQL |
| [Chapa Delivery](https://github.com/fabiogomes95/chapa-delivery) | Delivery de hamburgueria com Pix e acompanhamento em tempo real; protótipo | FastAPI, React, PostgreSQL |
| [Controle de Atendimentos do Cadastro Único](https://github.com/fabiogomes95/cadunico-extremoz) | App offline para a recepção do Cadastro Único; em produção | Electron, SQLite |
| [io.legenda](https://github.com/fabiogomes95/iolegenda) | Baixa e sincroniza legendas no Linux | Rust, Tauri, React |
| [KOrreio](https://github.com/fabiogomes95/korreio) | Arruma os metadados dos livros e manda para o Kindle, no Linux; em desenvolvimento | Python, Qt |
| [Luma Control](https://github.com/fabiogomes95/luma-control) | Gerencia a tela inicial de TVs LG; em desenvolvimento | Rust, Tauri, React |

## Atualmente estudando

Next.js e o ecossistema React, Prisma ORM, arquitetura multi-tenant, CI/CD e Docker Compose, testes automatizados com pytest.
