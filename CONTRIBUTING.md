# Hogyan küldj bejegyzést vagy ötletet

A [linuxbox.hu](https://linuxbox.hu) magyar nyelvű blog Linuxról és rendszergazdai apróságokról.
Bejegyzésötletet és kész írást is GitHub pull requestben (PR) várunk. Az ötlethez elég pár sor,
nem kell kidolgozni.

> A repó nyilvános, ezért a PR tartalmát bárki olvashatja, a még meg nem jelent vázlatot is.

## Ötlet beküldése

1. Forkold a repót, és nyiss egy új ágat.
2. Hozz létre egy `content/post/ÉÉÉÉ-HH-NN-rovid-cim/index.md` fájlt (ez GitHubon a böngészőből
   is megy: **Add file → Create new file**).
3. Másold bele az alábbi sablont, és töltsd ki.
4. Nyiss PR-t a `main` ágra, a címe legyen például `ötlet: WireGuard két telephely között`.

```markdown
---
author: a-neved
categories:
- linux
date: '2026-01-31T18:00:00Z'
tags:
- wireguard
title: 'WireGuard két telephely között'
draft: true
---
Miről szólna, milyen problémát old meg, kinek hasznos.

- amit érintene
- amit már kipróbáltál
- hasznos linkek
```

**A `draft: true` sor maradjon benne.** A `main` ágra kerülő változás automatikusan élesedik,
a vázlatként jelölt bejegyzés viszont nem jelenik meg az oldalon.

Jelezd a PR leírásában, hogy te írnád meg, vagy csak a témát javaslod.

## Kész bejegyzés beküldése

A menet ugyanaz, a `draft: true` maradhat: a megjelenéskor a karbantartó veszi ki.

### Fájlok és fejléc

- A könyvtár neve lesz a cikk címe az URL-ben (`https://linuxbox.hu/ÉÉÉÉ-HH-NN-rovid-cim/`).
  Kisbetűket, számokat és kötőjelet használj, ékezet nélkül.
- A képek az `index.md` mellé kerüljenek, és relatív névvel hivatkozz rájuk:
  `![Leírás](kepernyo.png)`.
- Kategóriából egy-kettő elég, lehetőleg a meglévők közül (például `linux`, `utils`, `security`,
  `site`). A címkék legyenek kisbetűsek.

### Tartalom

- Magyarul írj. A parancsok, hibaüzenetek és szakszavak maradhatnak eredetiben.
- Csak olyan parancsot és konfigurációt írj le, amit kipróbáltál. Add meg, melyik disztribúción
  és verzión.
- A kódblokkoknak mindig adj nyelvet (` ```bash `, ` ```text `, ` ```ini `), mert az oldal nem
  találja ki magától.
- Ha egy parancs törölhet, felülírhat vagy kizárhat a gépről, figyelmeztess előtte.
- Ne kerüljön be jelszó, kulcs, token, valódi belső hosztnév vagy IP-cím. A képernyőképeket is
  nézd át. Példának használd az `example.com` domaint és a `192.0.2.0/24` tartományt.
- Saját szöveget és saját képet küldj. Ha máshonnan idézel, jelöld meg a forrást.

A beküldött tartalom szerzői joga nálad marad. A PR megnyitásával hozzájárulsz, hogy a
linuxbox.hu megjelentesse, és szükség esetén szerkessze.

## Előnézet a saját gépen

Ötlethez nem szükséges. A téma a repóban van (`_vendor/`), így elég a
[Hugo](https://gohugo.io/installation/) (0.170 vagy újabb):

```bash
hugo server -D -F    # -D: vázlatok, -F: jövőbeli dátumú bejegyzések
```

Az oldal a <http://localhost:1313> címen érhető el.

## Mi történik a PR-rel

A karbantartó átnézi, megjegyzést ír vagy javítást kér. Egy PR csak egy ötletet vagy bejegyzést
tartalmazzon, és ne módosítson mást (témát, konfigurációt, workflow-t). Ha valami ilyesmiben
találtál hibát, arról nyiss külön issue-t vagy PR-t.

### Karbantartóknak

- Az ötlet-PR merge-elhető `draft: true` mellett, így a téma a repóban marad. Merge előtt
  ellenőrizd, hogy a sor tényleg ott van.
- Megjelentetéskor vedd ki a `draft: true` sort, és állítsd a dátumot (a könyvtárnévben is) a
  megjelenés napjára. A jövőbeli dátumú bejegyzést a build szó nélkül kihagyja, és később sem
  jelenik meg magától, csak egy újabb push után.
- A Markdownban a nyers HTML is lefut (`unsafe = true`), ezért idegen PR-ben nézd át a
  `<script>`, `<iframe>` és hasonló elemeket.
