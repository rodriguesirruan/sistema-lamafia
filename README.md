# Sistema de Automacao de Produtos para WhatsApp

Sistema completo em Node.js com:

- Express
- SQLite
- HTML, CSS e JavaScript puro
- Login simples com usuario e senha fixos
- Cadastro de produtos
- Agendamento de envios
- Integracao com WhatsApp via Baileys
- Endpoint externo `POST /api/produtos`

## Credenciais do painel

- Usuario: `admin`
- Senha: `123456`

## Como rodar

```bash
npm install
npm start
```

Depois acesse:

```bash
http://localhost:3000/login
```

## Configuracoes principais

Edite o arquivo `src/config.js` para ajustar:

- `port`
- `adminUser`
- `adminPassword`
- `sessionSecret`
- `whatsappGroupId`
- `timezone`

## Fluxo do WhatsApp

1. Inicie o servidor.
2. Um QR Code sera exibido no terminal.
3. Escaneie com o WhatsApp.
4. Defina o ID do grupo em `src/config.js`.
5. Cadastre produtos e crie agendamentos.
6. O cron verifica os agendamentos a cada minuto.
7. Ao enviar, o status muda para `enviado`.

## Endpoint de integracao

`POST /api/produtos`

Exemplo:

```json
{
  "nome": "Camisa Premium",
  "preco": 79.9,
  "link": "https://loja.com/produto/camisa",
  "imagem": "https://loja.com/imagens/camisa.jpg"
}
```

## Observacoes

- O endpoint `POST /api/produtos` fica liberado para integracao externa.
- Os demais endpoints do painel exigem sessao autenticada.
- Para evitar duplicidade, o sistema bloqueia agendamentos repetidos com mesmo produto e horario quando ainda estao pendentes.
- Se o WhatsApp estiver desconectado no horario do disparo, o agendamento permanece `pendente`.
