# Dudo 3D

Das chilenische Würfelspiel als 3D-Kneipentisch für den Browser: Becher schütteln, unter den eigenen Becher luschern, bieten, „¡Dudo!“ rufen.

## Was drin ist

- **Online mit Freunden:** Tisch eröffnen, 4-Buchstaben-Code oder Einladungslink teilen. Läuft per Peer-to-Peer (PeerJS) ohne eigenen Server. Der Browser des Hosts ist der Spielleiter.
- **Würfel pro Person einstellbar:** In der Lobby legt der Host für jede Person einzeln fest, mit wie vielen Würfeln sie startet (1–10). Mit Calzo kann man höchstens bis zur eigenen Startzahl zurückgewinnen.
- **Hausregeln:** Adler (die Einsen) als Joker, auf Adler bieten, mit Adlern eröffnen, Calzo, Obligar (Palifico). Alle einzeln schaltbar; Standard ist alles außer Obligar.
- **Weitere Hausregeln** (in der Lobby unter „Weitere Hausregeln“, standardmäßig aus): Fehlstart, Calzo jederzeit, Calzo nur bis zur Hälfte, Paso (optional mit Full House / alle verschieden), Picao, Siciliana, Obligar abierto & cerrado, blindes Gebot im Obligar.
- **Bots:** Freie Plätze mit Computer-Gegnern füllen. Verliert jemand die Verbindung, kann der Host per Klick einen Bot für diese Person weiterspielen lassen. Kommt sie zurück (gleicher Tab, neu laden, gleicher Code), spielt sie wieder selbst.
- **Avatare:** Hannchen, Hartwig, Mateo, Nanni, Pini (als Hund 🐶) und Thomas, dazu Gäste und Bot-Stammgäste.
- **Charakter-Editor:** „＋ Selbst bauen“ im Avatar-Menü. Mensch oder Hund, Frisur, Haar-, Haut- und Augenfarbe, Bart, Brille, Oberteil mit Muster, Hose, Hut, Extras und Kopfform, mit drehbarer 3D-Vorschau und Zufalls-Knopf. Eigene Figuren werden im Browser gespeichert und an die Mitspielenden übertragen. Über ✏️ lassen sie sich später bearbeiten.
- **Alle sehen alles, was man am Tisch sehen würde:** Wer unter den eigenen Becher luschert, kippt sichtbar den Becher an und beugt sich vor. Die Bots machen das auch.
- **Reaktionen:** 😂 Lachen, 😏 Grinsen, 🤔 Grübeln, 😱 Schock, 😡 Wut, 😭 Heulen, 👏 Klatschen, 🍻 Prost, 🐶 Wuff. Über den Knopf „Reagieren“, die Chat-Leiste oder die Tasten 1–9. Die Figur zeigt das passende Gesicht und eine Geste, über dem Kopf erscheint das Emoji.
- **Aufdecken der Reihe nach:** Nach „Dudo“ oder „Calzo“ werden die Becher nacheinander gehoben, beginnend beim Bieter. Die Würfel jeder Person liegen sortiert in einer Reihe, passende leuchten auf, und in der Tischmitte zählt ein großer Zähler mit.
- **Sound:** Würfel klackern rhythmisch im Lederbecher, der Becher knallt auf den Tisch, „¡Dudo!“ und „¡Calzo!“ per Sprachausgabe (Pini bellt), dazu Kneipen-Atmosphäre mit Gläserklirren (🍻-Knopf).
- **Bestenliste:** Siege, Siegquote, Ø Platz, Siegesserie, überlebte Runden (gesamt, Ø, Rekord), Dudo-Trefferquote, Calzo-Volltreffer, gehaltene Bluffs, dazu die letzten Spiele. Gezählt wird nach dem Namen, den man am Anfang eingibt. Gespeichert wird im Browser; wer zusammen an einem Tisch sitzt, gleicht seine Spiele automatisch ab. Bots und Solo-Spiele lassen sich ein- und ausblenden.
- **Achievements:** 🎲 Kniffel, 🛣️ Große Straße, 🏠 Full House, 🦅 Adlerhorst, 🎯 Punktlandung, 🧊 Eiskalter Bluff, 🔮 Hellseher, 🤡 Meilenweit daneben, 🕵️ Spürnase, 🤥 Lügenbaron, 📢 Großmaul, 🐦 Pechvogel, 🛡️ Unantastbar, 🔥 Comeback, 🏃 Marathon, 🐶 Hundeglück, 🥇 Der erste Sieg, 🍺 Stammgast, 👑 Seriensieger. Sie erscheinen als Einblendung für alle, die Figur jubelt mit Pokal. Am Spielende gibt es eine Statistik der Partie.
- **Live-Chat** mit Schnell-Emojis. Spielereignisse erscheinen ebenfalls im Chat.

Bedienung: Leertaste oder Klick auf den eigenen Becher = luschern. Tasten 1–9 = Reaktionen.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `dudo`.
2. Die Datei `index.html` aus diesem Ordner hochladen („Add file“ → „Upload files“).
3. Im Repository unter **Settings → Pages** bei „Branch“ `main` und Ordner `/ (root)` wählen und speichern.
4. Nach ein bis zwei Minuten läuft das Spiel unter `https://<dein-github-name>.github.io/dudo/`.

Ein Update: einfach die neue `index.html` hochladen und die alte ersetzen.

## Eigene Avatare ergänzen

In `index.html` nach `const AVATARS = {` suchen. Jede Person ist eine Zeile, zum Beispiel:

```js
lena:{label:'Lena', skin:'#f1c6a5', hair:{style:'ponytail',color:'#6b3b1f'}, eyes:'#3d6b4a', glasses:{shape:'round',color:'#222'}, top:{style:'hoodie',color:'#2f6f9f'}},
```

- Frisuren (`hair.style`): `short`, `buzz`, `side`, `fringe`, `quiff`, `long`, `bob`, `wavybob`, `braids`, `ponytail`, `bun`, `curly`, `afro`, `mohawk`, `bald`
- Bart (`beard.style`): `full`, `stubble`, `mustache`, `goatee`
- Brille (`glasses.shape`): `round`, `square`, `browline`
- Oberteil (`top.style`): `tee`, `shirt`, `hoodie`, `sweater`, `tank`; Muster über `pattern:'plaid'` (mit `color2`) oder `pattern:'knit'`
- Extras: `hat:{style:'beanie'|'cap'|'fedora'|'sombrero',color}`, `earrings:true`, `necklace:'#222'`, `freckles:true`, `brows:'thick'`, `head:{w:1.05,h:0.97}`
- Hund: `species:'dog', fur:'#c98a4b', fur2:'#f4ede3', furDark:'#5e3c22'`

## Gut zu wissen

- Schließt der Host den Tab, ist der Tisch weg. Die anderen sehen dann eine Meldung.
- Im selben Browser kann man mit mehreren Tabs gleichzeitig mitspielen (praktisch zum Ausprobieren).
- In manchen Firmen- oder Uni-WLANs blockiert eine Firewall Peer-to-Peer-Verbindungen. Dann hilft meist ein Handy-Hotspot.
- Der Quellcode ist in einzelne Teile gegliedert (Regeln, Bots, Spielleitung, Sound, Avatare, 3D-Szene, Netzwerk, Oberfläche) und steht nacheinander im `<script>` am Ende der Datei.
