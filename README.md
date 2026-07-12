# Crypto Arbitrage Pro

Sistema profissional de monitoramento e execução de arbitragem de criptomoedas entre múltiplas exchanges.

> **Aviso Importante**
>
> Este projeto é apenas uma ferramenta de automação. Ele **não garante lucro**, não elimina riscos financeiros e depende das condições do mercado, da liquidez, das taxas cobradas pelas exchanges e da velocidade de execução das ordens.

---

# Objetivo

Encontrar oportunidades de arbitragem entre diversas exchanges em tempo real, calcular o lucro líquido estimado e permitir que o usuário execute as operações manualmente ou, se desejar, configure a execução automática.

---

# Recursos

- Scanner em tempo real
- Comparação entre diversas exchanges
- Cálculo automático de taxas
- Cálculo de lucro líquido
- Dashboard Web
- Alertas via Telegram
- Histórico de operações
- Logs completos
- API REST
- Configuração por arquivo `.env`
- Docker
- Backtesting de estratégias (planejado)
- Arbitragem triangular (planejado)
- Funding Arbitrage (planejado)

---

# Exchanges suportadas

- Binance
- Bybit
- OKX
- Gate.io
- KuCoin
- Bitget
- MEXC

Novas exchanges podem ser adicionadas através da biblioteca CCXT.

---

# Tecnologias

- Python 3.13
- FastAPI
- CCXT
- PostgreSQL
- Redis
- React
- Docker
- Docker Compose
- Telegram Bot API

---

# Estrutura do Projeto

```
crypto-arbitrage-pro/

backend/
│
├── api/
├── scanner/
├── arbitrage/
├── executor/
├── exchanges/
├── database/
├── telegram/
├── config/
├── utils/
└── main.py

frontend/

database/

docker/

docs/

tests/

README.md
docker-compose.yml
requirements.txt
.env.example
```

---

# Fluxo do Sistema

```
Exchanges

↓

Scanner

↓

Comparação de preços

↓

Cálculo das taxas

↓

Lucro líquido

↓

Filtro mínimo

↓

Alerta

↓

Execução (opcional)

↓

Registro em banco de dados
```

---

# Como funciona

O scanner consulta continuamente os preços dos pares configurados.

Exemplo:

```
BTC/USDT

Binance

Compra
118250

Bybit

Venda
118980

Spread

0.62%
```

Após descontar todas as taxas, o sistema informa se existe uma oportunidade viável.

---

# Estratégias

## Arbitragem Spot

Compra em uma exchange.

Venda em outra.

---

## Arbitragem Triangular

USDT

↓

BTC

↓

ETH

↓

USDT

---

## Funding Arbitrage

Compra no mercado Spot.

Venda no mercado Perpétuo.

Recebimento das taxas de Funding quando aplicável.

---

# Configuração

Crie um arquivo:

```
.env
```

Exemplo:

```
BINANCE_API_KEY=

BINANCE_SECRET=

BYBIT_API_KEY=

BYBIT_SECRET=

OKX_API_KEY=

OKX_SECRET=

TELEGRAM_TOKEN=

CHAT_ID=

DATABASE_URL=

REDIS_URL=
```

---

# Instalação

Clone o projeto

```
git clone https://github.com/SEU-USUARIO/crypto-arbitrage-pro.git
```

Entre na pasta

```
cd crypto-arbitrage-pro
```

Instale as dependências

```
pip install -r requirements.txt
```

Execute

```
python main.py
```

---

# Docker

Construir

```
docker compose build
```

Executar

```
docker compose up
```

---

# Dashboard

O painel exibirá:

- Capital disponível
- Exchanges conectadas
- Oportunidades encontradas
- Spread
- Taxas
- Lucro estimado
- Histórico
- Status das APIs
- Estatísticas

---

# Telegram

Quando surgir uma oportunidade:

```
🚀 Arbitragem Detectada

Par:
BTC/USDT

Comprar:
Binance

Vender:
Bybit

Spread:
0.61%

Lucro líquido estimado:
US$42.10
```

---

# Segurança

- Nunca compartilhe suas chaves de API.
- Utilize permissões mínimas nas APIs.
- Evite habilitar saque nas chaves.
- Ative autenticação em dois fatores (2FA).
- Monitore regularmente os logs do sistema.

---

# Roadmap

- [x] Scanner de preços
- [x] Dashboard
- [x] Alertas Telegram
- [x] Integração CCXT
- [ ] Arbitragem triangular
- [ ] Funding Arbitrage
- [ ] Backtesting
- [ ] Machine Learning para filtragem de oportunidades
- [ ] Interface administrativa
- [ ] Deploy em nuvem
- [ ] Aplicativo mobile

---

# Contribuindo

1. Faça um Fork.
2. Crie uma branch.

```
git checkout -b feature/nova-funcionalidade
```

3. Faça as alterações.

4. Commit.

```
git commit -m "Nova funcionalidade"
```

5. Push.

```
git push origin feature/nova-funcionalidade
```

6. Abra um Pull Request.

---

# Licença

MIT License

---

# Aviso Legal

Este software é fornecido apenas para fins educacionais e de pesquisa.

Os usuários são totalmente responsáveis por qualquer operação financeira realizada utilizando este projeto.

Os desenvolvedores não se responsabilizam por perdas financeiras decorrentes do uso do sistema.

---

Desenvolvido para estudos em automação de arbitragem de criptomoedas.
