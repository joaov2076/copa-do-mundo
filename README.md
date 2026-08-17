# 🚀 Kit para começar a vender sites

Tudo que você precisa pra sair do zero e fechar o primeiro cliente:
o site que te vende, um template pronto pra revender e o material comercial completo.

---

## 📁 O que tem aqui

```
site-portfolio/      → SEU site. É o que você manda pro cliente ver.
templates/barbearia/ → Template vendável. Troca textos e cores = site novo.
negocio/             → O kit comercial (preço, script, proposta, contrato, legal).
```

---

## ▶️ Ver funcionando agora

```bash
python3 -m http.server 8000
```

Depois abra:
- Seu portfólio → http://localhost:8000/site-portfolio/
- Template barbearia → http://localhost:8000/templates/barbearia/

---

## 🎯 Por onde começar

👉 **Leia primeiro:** [`negocio/01-COMECE-AQUI.md`](negocio/01-COMECE-AQUI.md)

| Arquivo | Pra quê |
|---|---|
| [01 — Comece aqui](negocio/01-COMECE-AQUI.md) | Plano dos primeiros 30 dias |
| [02 — Preços](negocio/02-precos.md) | Quanto cobrar e como justificar |
| [03 — Scripts de venda](negocio/03-scripts-de-venda.md) | Mensagens prontas + objeções |
| [04 — Prospecção](negocio/04-lista-de-prospeccao.md) | Onde achar clientes na sua cidade |
| [05 — Como publicar](negocio/05-como-publicar.md) | Colocar o site no ar de graça |
| [06 — Proposta](negocio/06-modelo-de-proposta.md) | Documento que fecha venda |
| [07 — Contrato](negocio/07-modelo-de-contrato.md) | Te protege de calote |
| [08 — Legal (menor de idade)](negocio/08-legal-menor-de-idade.md) | Como receber dinheiro aos 17 |
| [09 — Checklist](negocio/09-checklist-de-entrega.md) | Não esquecer nada na entrega |

---

## ⚙️ O que personalizar antes de usar

No `site-portfolio/index.html`, procure por `TROQUE AQUI`:

1. Seu nome / nome da marca
2. Número de WhatsApp — formato `5544999999999` (55 + DDD + número)
3. @ do Instagram
4. Sua cidade
5. Preços (se quiser mudar os sugeridos)

No `site-portfolio/style.css`, mude as cores em `:root` pra ter outra identidade visual.

No template de barbearia, procure por `PERSONALIZAR`.

---

## 💡 O truque que mais funciona

Não espere o cliente pedir orçamento. **Faça o site dele antes**, publique num
link grátis e mande pronto. A taxa de resposta é muito maior — está explicado
em [`negocio/03-scripts-de-venda.md`](negocio/03-scripts-de-venda.md), seção 3.

---

## 🛠️ Stack

HTML, CSS e JavaScript puro. Sem build, sem dependência, sem `node_modules`.
Abre em qualquer lugar e publica arrastando a pasta na Netlify.
