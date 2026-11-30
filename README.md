# Naturê — Painel de Consultoras

Aplicativo web para consultoras autônomas de cosméticos organizarem clientes,
pedidos e lembretes de recompra. A consultora entra com a própria conta,
cadastra clientes, registra pedidos e vê na tela inicial **para quem ligar
hoje**, com mensagem de WhatsApp pronta (gerada por IA) para enviar.

**Autoria:** Vanessa Neres de Souza · 2026 · Todos os direitos reservados
(veja o arquivo `LICENSE`).

## O que o app faz

- **Login por consultora** — e-mail e senha ou Google. Cada consultora vê
  somente as próprias clientes e pedidos (isolamento no banco por RLS).
- **Cadastro de clientes** — nome, WhatsApp e observações, com busca.
- **Registro de pedidos** — produto, data, valor e "dura quantos dias", que
  define a data do lembrete de recompra.
- **Painel "Ligar hoje"** — contagem grande de quem precisa repor hoje ou está
  atrasada, mais a lista dos próximos 7 dias.
- **Mensagem de WhatsApp com IA** — botão que escreve uma mensagem curta e
  calorosa em português, editável antes de enviar.
- **Perfil** — nome e telefone da consultora, e sair da conta.
- **Funciona no celular, tablet e computador**, e pode ser instalado na tela
  inicial do Android (Chrome) e do iPhone (Safari).

## Como rodar

```sh
npm install
npm run dev
```

Abra `http://localhost:8080`.

O app precisa de um backend (banco de dados, autenticação e armazenamento) e
de uma chave de IA. As variáveis ficam em `.env` (banco) e no ambiente do
servidor (chave de IA). Sem elas, o cadastro e o login não funcionam.

## Estrutura

```
src/
  routes/
    __root.tsx                 cabeçalho do site, fontes, metadados
    index.tsx                  página inicial (apresentação)
    auth.tsx                   entrar / criar conta
    _authenticated/
      route.tsx                proteção de sessão
      painel.tsx               painel: Hoje, Clientes, Pedidos, Perfil
  lib/
    store.ts                   acesso aos dados (clientes, pedidos, perfil)
    ai-message.functions.ts    geração da mensagem de WhatsApp com IA
  integrations/                clientes de autenticação e banco
public/
  manifest.webmanifest         instalação como aplicativo
supabase/                      configuração do backend
drizzle/                       migrações do banco
LICENSE                        direitos autorais
```

## Tecnologias

React 19 · TypeScript · TanStack Start · Tailwind CSS 4 · Supabase (banco,
autenticação e armazenamento) · IA via gateway.
