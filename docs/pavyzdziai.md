# Naudojimo pavyzdžiai

## Python: kas šiandien švenčia vardadienį

```python
import csv, datetime, io, urllib.request

url = "https://dovanasuvardu.lt/duomenys/vardadieniai.csv"
tekstas = urllib.request.urlopen(url).read().decode("utf-8")
siandien = datetime.date.today().strftime("%m-%d")

vardai = [e["vardas"] for e in csv.DictReader(io.StringIO(tekstas)) if e["data"] == siandien]
print(", ".join(vardai))
```

## Python: kada vardo vardadienis

```python
import csv, io, urllib.request

url = "https://dovanasuvardu.lt/duomenys/vardadieniai.csv"
eilutes = csv.DictReader(io.StringIO(urllib.request.urlopen(url).read().decode("utf-8")))
datos = [e["data"] for e in eilutes if e["vardas"].lower() == "eglė"]
print(datos)
```

## JavaScript (naršyklėje arba Node.js 18+)

```javascript
const kalendorius = await (await fetch("https://dovanasuvardu.lt/duomenys/vardadieniai.json")).json();
const d = new Date();
const raktas = String(d.getMonth() + 1).padStart(2, "0") + "-" + String(d.getDate()).padStart(2, "0");
console.log(kalendorius[raktas].join(", "));
```

## Skaičiuoklėje

CSV failą galima atidaryti Excel ar Google Sheets: pasirinkite UTF-8 koduotę ir kablelį kaip skyriklį. Tada filtruokite pagal stulpelį `menuo` arba `vardas`.

Jei reikia ne duomenų, o paprasto sveikinimo vardadienio proga, idėjų rasite [sveikinimų su vardadieniu](https://dovanasuvardu.lt/sveikinimai-su-vardadieniu/) puslapyje.
