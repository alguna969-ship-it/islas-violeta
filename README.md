# IslasVioletas (Violet Islands)

An open, self-hostable standard and map that lets any community list verified safe places and public support services for women, without tracking anyone.

> **Status: concept stage.** There is no working software in this repository yet. This page describes what IslasVioletas is meant to be and the principles it will follow. Nothing here is a finished product.

## The problem

A woman who feels unsafe in the street often cannot quickly find which nearby shop, clinic or public office can give her a safe place to wait and call for help. Existing lists are scattered, closed, or tied to a single platform or app.

## The idea

An **island** is a place (a shop, a clinic, a public office, an organization) that has chosen to offer a safe, calm place to wait for help. IslasVioletas has three parts:

1. **An open data standard** that describes an island or a support service: what it is, its hours, its protocol, who verified it and when, and only coarse location.
2. **A self-hostable reference implementation**: a web map and API that any NGO, municipality or collective can run on its own.
3. **Guidelines** on privacy, safety and verification for people who offer shelter.

When a woman opens the app feeling unsafe, the nearest verified islands appear right away, together with emergency, psychological, emotional and legal support lines.

## Principles

- **No tracking.** The list of a city is downloaded to the device and distances are calculated there. Her position is never sent to a server or stored.
- **No account needed** to look at the map.
- **Works offline** once the city's list is on the phone.
- **Verified locally.** Islands are verified by local organizations, not by the platform, and every record shows who verified it and when.
- **Minimal data.** Only what is needed to find and trust a place.
- **Not a replacement for emergency services.** In an emergency, call 911 first. An island offers a safe place to wait; it does not offer physical protection.

## Draft data model (fictional example)

This is a sketch to discuss, not a final specification. All data below is invented.

```json
{
  "id": "isla-0001",
  "type": "shop",
  "name": "Example Pharmacy (fictional)",
  "area": "Fictional Neighborhood, Example City",
  "hours": "Mon-Sat 09:00-21:00",
  "protocol": "Staff offer a seat, a phone call and quiet while help arrives.",
  "verified_by": "Example Women's Collective (fictional)",
  "verified_on": "2027-01-15"
}
```

```json
{
  "id": "linea-0001",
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

- **v0.1:** data standard and privacy principles, public discussion.
- **Reference implementation:** web map, API and verification workflow.
- **Pilot:** a small verified network in Cuernavaca, Morelos, Mexico, built with local organizations.
- **v1.0:** documentation in Spanish and English and a deployment guide for other cities.

Dates will be published here when they are confirmed.

## Relationship to VigíaCuadra

IslasVioletas started from my work on [VigíaCuadra](https://vigiacuadra.com), a community alert app. VigíaCuadra could use IslasVioletas, but nobody needs VigíaCuadra to use IslasVioletas. The standard and the code are meant to stay independent and free.

## License

To be defined before the first release. The intention is an open license for both the code and the data standard.

## Contributing

Ideas, questions and criticism are welcome, especially from organizations that support women in situations of harassment or violence. Please open an issue. Do not post real personal data or real addresses of people in issues.

## Contact

Álvaro Guerra Nava, Cuernavaca, Morelos, México. vigiacuadra@gmail.com

---

## Resumen en español

IslasVioletas es una herramienta abierta e independiente para que cualquier comunidad registre lugares seguros verificados y teléfonos de apoyo para mujeres, sin rastrear a nadie. Está en etapa de concepto: todavía no hay software. Al abrir la app, aparecen de inmediato las islas verificadas más cercanas, calculadas en el propio teléfono. No sustituye al 911: ante una emergencia, llama primero al 911.
