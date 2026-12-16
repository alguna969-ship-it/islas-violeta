# IslasVioletas

An open-source, self-hostable map and data standard that lets any community list verified safe places and public support lines for women, without tracking anyone.

> **Status: early prototype.** The live page is a clickable demo with fictional data. No real places are verified yet, and it is not a service. In an emergency, call 911.

**Live demo:** https://alguna969-ship-it.github.io/islas-violeta/

## The problem

A woman facing street harassment, stalking or violence loses critical seconds looking for help. Commercial maps rank businesses, not safety, and public directories of safe places and support lines are scattered, unverified or closed.

## The idea

- An **isla** is a verified safe place (a shop, a public office, a community space) where a woman can wait calmly for help. It offers a safe place to wait, not physical protection.
- When a woman feels unsafe and opens the app, the nearest verified islas appear immediately.
- The same screen lists public support lines: emergency, legal, and psychological and emotional care.
- Anyone can host their own instance. Organizations verify the islas in their own city.

## Principles

- **No tracking.** The city's list is downloaded and distances are calculated on the phone. Her location is never sent or stored. It keeps working without internet.
- **Verified and transparent.** Every isla and every phone number shows its source, who verified it and when.
- **Open.** Free software under the MIT license, an open data format, and no vendor lock-in.
- **Honest limits.** It never replaces 911 or emergency services.
- **Independent.** It does not depend on any commercial app. VigíaCuadra, my separate paid neighborhood alert app, could use it, but nobody needs VigíaCuadra to use IslasVioletas.

## Draft data model

All values below are fictional.

```json
{
  "type": "isla",
  "name": "Example Pharmacy (fictional)",
  "lat": 18.9186,
  "lng": -99.2342,
  "hours": "Mon-Sat 9:00-21:00",
  "verified_by": "Example Women's Organization",
  "last_verified": "2027-01-15"
}
```

```json
{
  "type": "support_line",
  "kind": "psychological",
  "name": "Example Support Line (fictional)",
  "number": "000 000 0000",
  "coverage": "Example State",
  "source_url": "https://example.org/line",
  "last_verified": "2027-01-15"
}
```

Every support line must carry its source and the date it was last checked.

## Planned roadmap

- **v0.1:** open data standard, privacy principles and verification protocol, with public discussion.
- **Reference implementation:** a lightweight Progressive Web App for mid-range phones and low bandwidth.
- **Pilot:** a small verified network in Cuernavaca, Morelos, Mexico, built with local women's organizations.
- **v1.0:** documentation in Spanish and English, a self-hosting guide and a replication playbook.

Dates will be published here when they are confirmed.

## License

MIT. See [LICENSE](LICENSE).

## Contributing

Ideas, questions and criticism are welcome, especially from organizations that support women in situations of harassment or violence. Please open an issue. Do not post real personal data or real addresses of people in issues.

## Contact

Álvaro Guerra Nava, Cuernavaca, Morelos, México. vigiacuadra@gmail.com

---

## Resumen en español

IslasVioletas es una herramienta abierta e independiente para que cualquier comunidad registre lugares seguros verificados y teléfonos de apoyo para mujeres, sin rastrear a nadie. Está en etapa de prototipo: la página es una demo con datos ficticios y todavía no hay lugares reales verificados. Al abrir la app, aparecen de inmediato las islas verificadas más cercanas, calculadas en el propio teléfono. Una isla ofrece un lugar seguro para esperar ayuda, no protección física. No sustituye al 911: ante una emergencia, llama primero al 911.
