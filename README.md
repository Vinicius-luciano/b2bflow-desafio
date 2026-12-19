# B2BFlow — Desafio: mensagens de WhatsApp

Automação em **Python** que lê contatos cadastrados no **Supabase** e envia mensagens personalizadas de **WhatsApp** pela **Z-API**.

## Como funciona

1. Busca até 3 contatos na tabela `contacts` do Supabase.
2. Para cada contato válido, envia a mensagem `Olá, {nome} tudo bem com você?` pela Z-API.
3. Registra em log cada envio, erro HTTP ou falha de requisição, e resume quantas mensagens foram entregues.

Credenciais ficam fora do código, em variáveis de ambiente carregadas com `python-dotenv`.

## Stack

- Python
- Supabase (banco de dados de contatos)
- Z-API (envio de mensagens de WhatsApp)
- Requests (chamadas HTTP)
- python-dotenv (variáveis de ambiente)

## Setup da tabela (Supabase)

No painel do Supabase, abra o **SQL Editor** e execute:

```sql
CREATE TABLE contacts (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    phone TEXT NOT NULL
);

INSERT INTO contacts (name, phone) VALUES
    ('Maria', '5511999990001'),
    ('João', '5511999990002'),
    ('Ana', '5511999990003');
```

## Variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
SUPABASE_URL=
SUPABASE_KEY=
ZAPI_INSTANCE_ID=
ZAPI_TOKEN=
ZAPI_CLIENT_TOKEN=
```

| Variável | Onde encontrar |
|---|---|
| `SUPABASE_URL` | Supabase → Settings → API → Project URL |
| `SUPABASE_KEY` | Supabase → Settings → API → anon/public key |
| `ZAPI_INSTANCE_ID` | Z-API → Instâncias Web → ID |
| `ZAPI_TOKEN` | Z-API → Instâncias Web → Token |
| `ZAPI_CLIENT_TOKEN` | Z-API → Segurança → Token de segurança da conta |

## Como rodar

```bash
pip install -r requirements.txt
python main.py
```

## Status

Desafio técnico concluído: leitura de contatos, envio personalizado, tratamento de erros e logs de acompanhamento.
