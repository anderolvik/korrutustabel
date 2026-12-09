# Korrutustabeli seiklus

Mänguline veebirakendus korrutustabeli 1–10 õppimiseks lastele (7–10 a). Mitu last, igaühel oma kleebised ja statistika.

**Mängi:** https://anderolvik.github.io/korrutustabel/

## Kuidas andmed salvestuvad

Kõik on üks fail: `index.html`. Vastused salvestatakse privaatsesse hoidlasse
[anderolvik/korrutustabel-data](https://github.com/anderolvik/korrutustabel-data), iga laps eraldi kausta:

- `data/<lapse-id>/profiil.json`
- `data/<lapse-id>/<AAAA-KK>.json` (vastused päevade kaupa)

Rakendus kasutab GitHubi API-t ja *fine-grained* võtit, millel on ainult selle ühe hoidla
**Contents: Read and write** õigus. Võti kleebitakse igas arvutis üks kord lehele **Seaded (lapsevanemale)**
ja see jääb selle brauseri mällu (localStorage).

Vastused salvestuvad kohe ka arvuti brauserisse ja saadetakse GitHubi vooru lõpus (või hiljemalt 45 s pärast).
Kui internet on maas, jäävad need järjekorda ja lähevad teele järgmisel korral. Kui kaks arvutit salvestavad
korraga, liidetakse vastused kokku, midagi ei kao.
