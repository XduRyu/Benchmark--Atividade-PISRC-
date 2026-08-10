# 🥬 Empório da Horta — Benchmark de Arquitetura

Estudo comparativo de arquitetura de TI para um e-commerce fictício de hortifruti e mercearia, avaliando desempenho, disponibilidade e custo em dois cenários: operação normal do dia a dia e pico de demanda durante uma campanha promocional.

O objetivo é responder, com dados e em linguagem acessível, uma pergunta simples: **a infraestrutura atual aguenta a loja cheia, ou o cliente perde a compra por lentidão?**

## 📋 Sobre o estudo

O benchmark compara duas arquiteturas na AWS, medindo os mesmos indicadores nas duas:

- Tempo de resposta médio
- Taxa de erros
- Disponibilidade (uptime)
- Custo mensal estimado de infraestrutura

| | Caso 1 — Dia comum | Caso 2 — Semana do Cliente |
|---|---|---|
| **Arquitetura** | Servidor único (EC2) + banco em instância única (RDS) | Load Balancer + Auto Scaling + réplicas de leitura + cache (ElastiCache) |
| **Usuários simultâneos** | ~350 | ~4.200 |
| **Tempo de resposta médio** | 165 ms | 395 ms |
| **Disponibilidade** | 100% | 99,8% |

O detalhamento completo, com a metodologia e a análise de cada cenário, está no arquivo [`BENCHMARK.md`](./BENCHMARK.md).

## 📁 Estrutura do repositório

```
.
├── BENCHMARK.md                    # Estudo completo (markdown)
├── Benchmark_Emporio_da_Horta.docx # Versão em Word do mesmo estudo
├── LICENSE                         # Licença MIT
└── .gitignore                      # Ignorados de projetos .NET / Visual Studio
```

## 🛠️ Tecnologias mencionadas no estudo

- AWS EC2 (instâncias de aplicação)
- Amazon RDS (banco de dados relacional)
- Elastic Load Balancer + Auto Scaling
- Amazon ElastiCache (cache em memória)
- k6 (testes de carga)

## 👤 Autor

**Eduardo Montanha da Rocha**
Estudante de Segurança da Informação/Cibersegurança — FATEC Araraquara

## 📄 Licença

Este projeto está sob a licença MIT — veja o arquivo [LICENSE](./LICENSE) para mais detalhes.
