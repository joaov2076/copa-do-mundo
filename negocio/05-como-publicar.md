# 🌐 Como colocar o site no ar (de graça)

## Opção 1 — Vercel (recomendada, mais fácil)

1. Crie conta em **vercel.com** (login com GitHub)
2. Instale a CLI: `npm i -g vercel`
3. Dentro da pasta do site: `vercel --prod`
4. Pronto — você recebe um link tipo `barbearia-xyz.vercel.app`

**Ou sem terminal nenhum:** arraste a pasta em vercel.com/new → deploy.

## Opção 2 — Netlify Drop (mais fácil ainda)

1. Acesse **app.netlify.com/drop**
2. Arraste a pasta do site pra tela
3. Site no ar em 10 segundos

Ótimo pra mandar o "modelo grátis" pro cliente antes de fechar.

## Opção 3 — GitHub Pages (grátis pra sempre)

1. Crie um repositório público
2. Suba os arquivos
3. Settings → Pages → Branch `main` → Save
4. Fica em `seuusuario.github.io/nome-do-repo`

---

## Domínio próprio (o que o cliente paga separado)

| Onde | Preço/ano | Observação |
|---|---|---|
| **registro.br** | ~R$ 40 (.com.br) | Oficial do Brasil, o mais confiável |
| Hostinger / GoDaddy | R$ 50 – 90 (.com) | Cuidado com renovação cara |

### ⚠️ Regra de ouro do domínio

**Registre SEMPRE no CPF/CNPJ do cliente, com o e-mail dele.**

Motivo: se o domínio ficar no seu nome, você vira refém do relacionamento e
isso gera briga feia depois. Ganhe a confiança dele fazendo certo. Cobre
uma taxa de "configuração de domínio" (R$ 100) pelo seu trabalho.

### Como ligar o domínio na Vercel

1. Vercel → Project → Settings → Domains → adicionar o domínio
2. No registro.br, aponte os **servidores DNS** para os que a Vercel indicar
3. Espere de 15 min a 24h pra propagar

---

## E-mail profissional (extra que você pode cobrar)

`contato@nomedocliente.com.br` passa muito mais confiança que gmail.

- **Zoho Mail** — plano gratuito para 1 usuário
- **Google Workspace** — ~R$ 30/mês por usuário

Cobre R$ 150 pra configurar. Leva 20 minutos.

---

## Checklist antes de mandar o link pro cliente

- [ ] Abre no celular sem quebrar
- [ ] Todos os botões de WhatsApp funcionam e abrem a conversa certa
- [ ] Nenhum texto "Lorem ipsum" ou placeholder sobrando
- [ ] Nenhum comentário `PERSONALIZAR` visível no site
- [ ] Título da aba está certo (não é "Document")
- [ ] O mapa aponta pro endereço certo
- [ ] Testou no Chrome e no navegador do Instagram
