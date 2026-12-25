# Happy — Localizador de Orfanatos (NLW #3)

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Handlebars](https://img.shields.io/badge/Templates-Handlebars-000000?style=flat-square)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Aplicação web desenvolvida durante a **Next Level Week #3 (Rocketseat)** para conectar visitantes a casas de acolhimento institucional, permitindo visualizar pontos no mapa interativo, consultar horários/instruções de visita e cadastrar novos locais em banco **SQLite**.

## Stack

- **Back-end:** Node.js + Express
- **Renderização:** Handlebars (`.hbs`)
- **Persistência:** SQLite (`sqlite-async`)
- **Front-end:** HTML5, CSS3 e JavaScript (Leaflet para mapas)

## Como rodar localmente

```bash
git clone https://github.com/Demanxier/nlw_Happy.git
cd nlw_Happy

npm install
npm start
```

Depois acesse `http://localhost:5500` no navegador.

## Licença

MIT — veja [LICENSE](LICENSE).
