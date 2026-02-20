# 📊 Automação de Relatório de Pagamentos com Python

Este projeto é uma automação simples desenvolvida em Python que:

- Lê um arquivo Excel com dados de clientes
- Conta a quantidade de pagamentos por status
- Gera automaticamente um novo relatório consolidado em Excel

---

## 🚀 Tecnologias Utilizadas

- Python 3
- Biblioteca openpyxl
- Git (versionamento)

---

## 📁 Estrutura Esperada do Arquivo `clientes.xlsx`

O arquivo de entrada deve conter:

| Coluna A | Coluna B   |
|----------|------------|
| Nome     | Status     |

Os status esperados são:

- `Pago`
- `Pendente`
- `Cancelado`

---

## ⚙️ Como Executar o Projeto

1. Instale a biblioteca necessária:

```bash
pip install openpyxl
