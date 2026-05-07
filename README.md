# XPN Digital — Máquina de Reuniões
### Landing Page · FAP01

URL de produção: **https://maquinadereunioes.com/fap01**

---

## Estrutura

```
xpn-fap01/
├── fap01/
│   └── index.html       ← página completa (self-contained)
├── CNAME                ← aponta o domínio customizado
└── README.md
```

## Deploy

Hospedado via **GitHub Pages** com domínio customizado.

### DNS necessário (configurar no registrador do domínio)

| Tipo  | Nome | Valor                   |
|-------|------|-------------------------|
| A     | @    | 185.199.108.153         |
| A     | @    | 185.199.109.153         |
| A     | @    | 185.199.110.153         |
| A     | @    | 185.199.111.153         |
| CNAME | www  | SEU_USUARIO.github.io   |

> Propagação de DNS pode levar até 24h.

## Atualizar a página

```bash
cd xpn-fap01
# edite fap01/index.html
git add .
git commit -m "atualiza landing page"
git push
```

GitHub Pages publica automaticamente em ~60 segundos.
