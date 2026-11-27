<p align="center">
  <a href="https://tzayadet.github.io/CTF/"><img src="docs/assets/ctf-arena.png" alt="Bandera morada con un símbolo de terminal verde frente al radar de una arena CTF." width="100%"></a>
</p>

<h1 align="center">CTF ARENA</h1>

<p align="center">Write-ups de competición, retos de SQL y laboratorios de seguridad de <a href="https://github.com/tzayadet">Tzayadet</a>.</p>

<p align="center">
  <a href="https://tzayadet.github.io/CTF/"><img alt="Abrir CTF Arena" src="https://img.shields.io/badge/Abrir-CTF%20Arena-C9FA58?style=for-the-badge&amp;labelColor=181426"></a>
  <a href="#índice"><img alt="Ir al índice de retos" src="https://img.shields.io/badge/Cat%C3%A1logo-38%20entradas-BE9BFC?style=for-the-badge&amp;labelColor=181426"></a>
  <a href="#arachne--redr"><img alt="Ver Arachne en RedR" src="https://img.shields.io/badge/RedR-Arachne-F3A971?style=for-the-badge&amp;labelColor=181426"></a>
</p>

---

## Índice

Los enlaces abren el write-up, las notas, las soluciones o la clasificación de equipo según la documentación disponible.

| Reto o práctica | Área | Plataforma o contexto | Equipo | Documentación |
| --- | --- | --- | --- | --- |
| D · First Dig | Welcome | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Leer write-up](261127%20RedRNoviembre.md#d--10-puntos) |
| GD · Grave Digger | Reverse | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Leer write-up](261127%20RedRNoviembre.md#gd--reverse--100-puntos) |
| hu.man? · only human??! | DFIR | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Leer write-up](261127%20RedRNoviembre.md#human--dfir--100-puntos) |
| Ouija | Misc | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Ver clasificación](https://qualification.redx.site/teams/216) |
| Grave automaton | Misc | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Ver clasificación](https://qualification.redx.site/teams/216) |
| Tombstone typeface | Misc | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Ver clasificación](https://qualification.redx.site/teams/216) |
| The Only Guests | OSINT | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Ver clasificación](https://qualification.redx.site/teams/216) |
| Ten Years Is Long Enough | OSINT | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Ver clasificación](https://qualification.redx.site/teams/216) |
| Russian zombi | OSINT | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Ver clasificación](https://qualification.redx.site/teams/216) |
| Ashes in the Water | OSINT | RedR · Noviembre 2026 | [Arachne](#arachne--redr) | [Ver clasificación](https://qualification.redx.site/teams/216) |
| Bandit | Linux | OverTheWire | — | [Leer notas](Bandit.md) |
| Captain Linux | Linux | Hackviser | — | [Leer notas](CaptainLinux.md) |
| Empire Breakout | Linux | VulnHub | — | [Leer notas](EmpireBreakout.md) |
| The Planets · Earth | Linux | VulnHub | — | [Leer notas](ThePlanetsEarth.md) |
| Escalada en el Servidor | Linux | Umbral CTF | — | [Leer notas](EscaladaEnServidor.md) |
| Windows RDC | Windows | Hackviser | — | [Leer notas](Windows_RDC.md) |
| Windows PowerShell | Windows | Hackviser | — | [Leer notas](Windows_Powershell.md) |
| EdgeCache | Web | Six Hack Academy | — | [Leer notas](EdgeCache.md) |
| Boolean-based SQL Injection | Web | Laboratorio | — | [Leer notas](BooleanSQL_Injection.md) |
| MySQL Query Gate | Web | Hackviser | — | [Leer notas](MySQL%20Query%20Gate.md) |
| Query Gate | Web | Laboratorio | — | [Leer notas](Query_Gate.md) |
| Secure Command | Web | Laboratorio | — | [Leer notas](Secure_Command.md) |
| SQL Basics | SQL | Práctica de consultas | — | [Leer notas](https://github.com/tzayadet/SQL-Basics) |
| SQL Police Department | SQL | SQL Police Department | — | [Ver soluciones](https://github.com/tzayadet/SQL-Police-Department) |
| Lost at SQL | SQL | Lost at SQL | — | [Ver soluciones](https://github.com/tzayadet/SQL-Lost-at-SQL) |
| SQL · Simple WHERE and ORDER BY | SQL | Codewars | — | [Ver solución](https://github.com/tzayadet/Codewars/blob/main/sql_simple_where_order_by.sql) |
| ProFTPD CVE-2015-3306 | Servicios de red | Laboratorio | — | [Leer notas](ProFTPD_CVE-2015-3306.md) |
| Telnet Recon | Servicios de red | Laboratorio | — | [Leer notas](Telnet_Recon.md) |
| Gandalf CTF AI | Seguridad de IA | Lakera | — | [Leer notas](Gandalf_CTF_AI.md) |
| WiFiChallenge Lab 2025 | Wi-Fi | WiFiChallenge Lab | — | [Leer notas](PentestingCTF.md) |
| Glass Sentinel | Threat Hunting | Laboratorio | — | [Ver laboratorio](https://github.com/tzayadet/Threat-Hunting-_GLASS-SENTINEL) |
| ENS Blackout | Simulación | Simulación formativa | — | [Ver simulador](https://github.com/tzayadet/ENS_Blackout) |
| No Country · Septiembre 2025 | Simulación | No Country | — | [Leer notas](NoCountrySim_Sep25.md) |
| Command Challenge | Otros | Laboratorio | — | [Leer notas](Command_Challenge.md) |
| IT Challenge · Kahoot 2025 | Otros | Kahoot | — | [Leer notas](ITChallengeKahoot2025.md) |
| Respuesta a incidentes y forense | DFIR | 8200 Cyber Bootcamp | — | [Ver laboratorio](https://github.com/tzayadet/8200Bootcamp/blob/main/02-incident-resp-forensics/README.md) |
| Detección en SecOps | Detección | 8200 Cyber Bootcamp | — | [Ver laboratorio](https://github.com/tzayadet/8200Bootcamp/blob/main/03-secops-detect/README.md) |
| Criptografía aplicada | Criptografía | 8200 Cyber Bootcamp | — | [Ver laboratorio](https://github.com/tzayadet/8200Bootcamp/blob/main/02-cryptography/README.md) |

---

## Equipos

### Arachne · RedR

Equipo de Tzayadet en la clasificación de RedReaper del 27 de noviembre de 2026. [Ver clasificación de Arachne.](https://qualification.redx.site/teams/216)

<details>
<summary>Ver captura de la clasificación de RedR</summary>
<p><a href="docs/assets/redr-arachne.png"><img src="docs/assets/redr-arachne.png" alt="Captura de RedReaper con el equipo Arachne, sus integrantes y los retos resueltos en la clasificación." width="700"></a></p>
</details>

---

## Alcance y atribución

Las prácticas corresponden a CTF, máquinas vulnerables y laboratorios autorizados. Los retos y materiales de terceros pertenecen a sus autores y se rigen por las condiciones de cada plataforma.
