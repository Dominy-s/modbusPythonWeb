# modbusPythonWeb: acionamento de CLP pela internet

Projeto da **Especialização Técnica em Internet das Coisas do SENAI Uberaba (2024)**, desenvolvido a partir do código-base da turma.
Uma página web liga e desliga uma lâmpada conectada a um **CLP**, passando por um servidor na nuvem e por um script Python que se comunica com o CLP via **Modbus TCP**.

## Arquitetura

```
Página web ──POST──▶ Servidor Node.js ◀──GET── Servidor local Python ──Modbus TCP──▶ CLP ──▶ lâmpada
(paginaWeb/)        (servidorNuvem/)          (servidorLocal/)
```

1. **Página web** (`paginaWeb/index.html`): botão "Lâmpada 01" que alterna o estado e envia `{"l1": 0 ou 1}`.
2. **Servidor na nuvem** (`servidorNuvem/index.js`): API em Node.js/Express que guarda o último estado.
3. **Servidor local** (`servidorLocal/index.py`): script Python que lê o estado e escreve a bobina do CLP com `pyModbusTCP`. Pode ficar rodando em segundo plano com o PM2.

## Tecnologias

HTML, JavaScript, Node.js (Express), Python, pyModbusTCP, Modbus TCP, PM2.

## Como executar

```bash
# servidor na nuvem
npm install
node servidorNuvem/index.js

# servidor local (na mesma rede do CLP)
pip install pyModbusTCP requests
pm2 start servidorLocal/index.py --interpreter python3
```

Ajuste o endereço do servidor na página e no `index.py`, e o IP do CLP no `index.py`.

## Autor

**Dominy Donizetti Silva**, estudante de Análise e Desenvolvimento de Sistemas (IFTM)
[LinkedIn](https://www.linkedin.com/in/dominy-donizetti-b456b9249/)
