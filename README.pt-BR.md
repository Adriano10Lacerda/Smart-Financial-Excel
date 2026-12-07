# Smart Financial Excel

Português · [English](README.md)

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![VBA](https://img.shields.io/badge/VBA-Macros-5C2D91?style=flat)
![Status](https://img.shields.io/badge/Status-Em_desenvolvimento-orange?style=flat)
![License](https://img.shields.io/badge/Licen%C3%A7a-MIT-green?style=flat)

**Controle financeiro pessoal inteligente, feito em Microsoft Excel e VBA.**

O Smart Financial transforma a planilha tradicional de gastos em uma ferramenta visual e interativa: lançamentos, contas, categorias e metas de economia em um modelo de dados estruturado, com um dashboard que resume sua saúde financeira.

---

## Estrutura da planilha

| Aba | Finalidade |
|---|---|
| **Dashboard / Dashboard_V2** | Resumo visual: saldo, receitas x despesas, indicadores |
| **Lançamentos** | Cada receita ou despesa: data, tipo, categoria, valor, conta, forma de pagamento, status |
| **Contas** | Contas bancárias, carteiras e cartões, com saldo inicial |
| **Categorias** | Categorias de receita e despesa |
| **Metas** | Metas de economia com valor objetivo, progresso e prazo |
| **FormasPagamento** | Dinheiro, débito, crédito, PIX etc. |
| **Configurações** | Listas e parâmetros usados pela planilha |

## Funcionalidades

**Disponíveis**
- Modelo de dados organizado (lançamentos, contas, categorias, metas, formas de pagamento)
- Dashboard financeiro
- Projeto VBA incluído na pasta de trabalho (`.xlsm`)

**Planejadas**
- Indicadores de saúde financeira
- Relatórios por período e categoria
- Personagem interativo que muda de estado conforme a situação financeira
- Formulários de lançamento automatizados com VBA

## Como usar

1. Baixe o arquivo [`Excel/Smart-Financial-Excel.xlsm`](Excel/Smart-Financial-Excel.xlsm).
2. Abra no Microsoft Excel (Windows, Microsoft 365 ou 2016+).
3. Se o Excel bloquear as macros: clique com o botão direito no arquivo → **Propriedades** → marque **Desbloquear** → **OK**, depois reabra e clique em **Habilitar Conteúdo**.

> Habilite macros apenas em arquivos confiáveis. Todo o código VBA está na pasta de trabalho e pode ser revisado em **Desenvolvedor → Visual Basic**.

## Roadmap

- [x] Modelo de dados e abas base
- [x] Primeira versão do dashboard
- [ ] Formulários de lançamento (UserForms VBA)
- [ ] Indicadores e relatórios
- [ ] Estados visuais / personagem interativo
- [ ] Exportar os módulos VBA para `src/` para versionar no GitHub

## Autor

**Adriano Felix Lacerda**: [GitHub](https://github.com/Adriano10Lacerda)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
