# Bei VanguardMod mitmachen

**English:** [CONTRIBUTING.md](CONTRIBUTING.md)

Danke, dass du helfen willst! Alle Beteiligten halten sich an unseren
[Verhaltenskodex](translations/CODE_OF_CONDUCT.de.md). Das ist der Leitfaden für die ganze
Organisation. Er gilt für jedes öffentliche VanguardMod-Repository; hat
ein Repository eine eigene `CONTRIBUTING.md`, ergänzt sie diese Regeln
um Build- und Test-Schritte für genau dieses Repository.

| Repository | Inhalt | Repo-Leitfaden |
|---|---|---|
| [vanguard](https://github.com/vanguardmod/vanguard) | die Mod (C, ETLegacy-SDK) | [CONTRIBUTING.de.md](https://github.com/vanguardmod/vanguard/blob/main/CONTRIBUTING.de.md) |
| [docs](https://github.com/vanguardmod/docs) | das Handbuch (AsciiDoc, EN + DE) | [CONTRIBUTING.de.md](https://github.com/vanguardmod/docs/blob/main/CONTRIBUTING.de.md) |
| [server-tools](https://github.com/vanguardmod/server-tools) | Config Builder, Server-Updater (Python) | [CONTRIBUTING.de.md](https://github.com/vanguardmod/server-tools/blob/main/CONTRIBUTING.de.md) |
| [media](https://github.com/vanguardmod/media) | Screenshots für Handbuch und Website | [CONTRIBUTING.de.md](https://github.com/vanguardmod/media/blob/main/CONTRIBUTING.de.md) |

Website, der Anti-Cheat WolfGuard und die Dev-Werkzeuge sind private
Repositories; Zugang gibt es auf Einladung.

## Bugs melden

- **Normale Bugs und Ideen:** Eröffne ein Issue in dem Repository, zu
  dem das Problem gehört (Absturz oder Gameplay → `vanguard`, falscher
  Text im Handbuch → `docs`, Config Builder → `server-tools`). Die
  Issue-Formulare fragen nach Version, Plattform und Schritten; bitte
  füll sie aus, auf Deutsch oder Englisch. Unsicher, welches
  Repository? Nimm `vanguard`.
- **Sicherheitslücken, WolfGuard-/Anti-Cheat-Umgehungen, Wege um einen
  Bann herum: niemals in einem öffentlichen Issue.** Ein öffentlicher
  Bericht gibt die Umgehung jedem Cheater in die Hand, bevor sie
  behoben ist. Melde sie privat, wie in [SECURITY.md](SECURITY.md)
  beschrieben.
- Poste nie IP-Adressen, GUIDs, Passwörter, rcon-Passwörter oder
  persönliche Daten anderer in einem Issue; schneide sie aus Logs und
  Screenshots heraus.

## Ablauf

1. Bei allem, was größer als ein kleiner Fix ist, eröffne zuerst ein
   Issue, damit wir uns auf den Weg einigen.
2. Forke das Repository (oder, mit Schreibrechten, lege einen Branch
   an) von `main`. Branch-Namen: `feat/<thema>`, `fix/<thema>`,
   `docs/<thema>`, `chore/<thema>`.
3. Setz die Änderung um, **mit Tests, wo das Repository Tests hat**,
   und lass die Prüfungen des Repositorys lokal laufen (siehe seine
   `CONTRIBUTING.md`).
4. Öffne einen Pull Request gegen `main` und füll die Checkliste der
   PR-Vorlage aus. Die CI muss grün sein, bevor etwas gemergt wird.
5. Ein Maintainer reviewt und mergt. Bitte kein Force-Push mehr, sobald
   das Review läuft; schieb stattdessen neue Commits nach.

## Regeln für jeden Pull Request

### Conventional Commits

Commit-Nachrichten folgen [Conventional Commits](https://www.conventionalcommits.org/):

    <typ>(<optionaler bereich>): <zusammenfassung im imperativ, klein>

    <optionaler text: was sich geändert hat und warum>

Typen: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`,
`chore`. Beispiele: `feat(admin): add !mute`,
`fix(config-builder): keep stdlib packages in the bundle`. Commit-
Nachrichten sind englisch. Eine logische Änderung pro Commit.

### Alles kommentieren

Jede Funktion, jeder nicht offensichtliche Block und jeder Config- oder
Daten-Eintrag, den du hinzufügst oder änderst, bekommt einen Kommentar,
der erklärt, **warum** es ihn gibt und womit er zusammenspielt, nicht
nur, was er tut. Ändert sich das Verhalten, passt du den Kommentar im
selben Commit an. Von ETLegacy übernommener Code behält seinen Stil;
kommentiere deine eigenen Ergänzungen darin. Lass reines Rauschen wie
`/* increment i */` weg. Kommentare sind englisch.

### Changelog

Jedes Repository führt ein Changelog im Format
[Keep a Changelog](https://keepachangelog.com/de/1.1.0/).
**Trag mit jeder Änderung eine Zeile unter `[Unreleased]` ein**, in der
passenden Gruppe (Added / Changed / Fixed / Removed / Security),
geschrieben für die Leute, die es benutzen. Die Mod (`vanguard`) führt
ihr Changelog in `docs/RELEASE_NOTES.md` unter `## Unreleased`; die
`CHANGELOG.md` im Wurzelverzeichnis dort erklärt das. Beim Release wird
`[Unreleased]` zu den Release Notes, deine Zeile lesen also Spieler und
Admins.

### Englisch und Deutsch

Alles, was Nutzer sehen, gibt es **auf Englisch und Deutsch**:
Handbuchseiten, Texte im Config Builder, Website-Texte, README-
Abschnitte für Nutzer. Englisch ist die Quelle; eine Änderung an
sichtbarem Text aktualisiert beide Sprachen im selben Pull Request.
Wenn du kein Deutsch (oder kein Englisch) schreiben kannst, sag es im
Pull Request, dann ergänzt ein Maintainer die Übersetzung vor dem
Merge. Code, Kommentare und Commit-Nachrichten sind englisch.

### Dokumentation

Aktualisiere die README des Repositorys, wenn deine Änderung etwas
betrifft, das dort beschrieben ist (Features, Build-Schritte, Status).
Änderungen an Cvars oder Befehlen brauchen auch das Handbuch in
[docs](https://github.com/vanguardmod/docs).

### Keine Geheimnisse

Committe nie Passwörter, rcon-Passwörter, Tokens, Schlüssel,
`.env`-Dateien, private Serveradressen oder persönliche Daten, auch
nicht in Tests, Logs oder Screenshots. Ist es doch passiert, sag sofort
einem Maintainer Bescheid; die Datei in einem späteren Commit zu
löschen, entfernt sie nicht aus der Historie.

## Lizenz von Beiträgen

Code-Beiträge zu `vanguard`, `docs` und `server-tools` stehen unter der
Lizenz des Repositorys (GPL-3.0-or-later). Das Repository `media` ist
nicht offen lizenziert; lies seine README, bevor du Bilder einreichst.

## Fragen

Frag auf [Discord](https://discord.gg/umnM8wVrth) oder in einem Issue.
