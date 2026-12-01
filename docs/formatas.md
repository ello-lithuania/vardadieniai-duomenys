# Failai ir laukai

## vardadieniai.csv

Kableliais atskirtas failas, UTF-8 koduotė, pirmoje eilutėje – stulpelių pavadinimai.

| Stulpelis | Tipas | Aprašymas | Pavyzdys |
|---|---|---|---|
| `data` | tekstas `MM-DD` | vardadienio data be metų | `01-01` |
| `menuo` | sveikasis skaičius | mėnuo (1–12) | `1` |
| `diena` | sveikasis skaičius | mėnesio diena (1–31) | `1` |
| `vardas` | tekstas | vardas su lietuviškomis raidėmis | `Arvaidas` |

Vienai datai tenka keli vardai, todėl ta pati `data` kartojasi keliose eilutėse. Kiekvienos dienos pirmieji vardai nurodyti visuose tikrintuose kalendoriuose, toliau eina retesni, dažniausiai baltiškos kilmės vardai.

## vardadieniai.json

Objektas, kurio raktai – datos `MM-DD`, o reikšmės – tos dienos vardų masyvai ta pačia tvarka kaip CSV faile:

```json
{
  "01-01": ["Arvaidas", "Arvaidė", "..."],
  "01-02": ["..."]
}
```

## Pastabos

- Vasario 29 d. vardai įtraukti – keliamaisiais metais juos verta rodyti atskirai.
- Datos nurodytos be metų: vardadieniai kasmet tie patys.
- Rinkinys atnaujinamas kartu su [vardadienių kalendoriumi](https://dovanasuvardu.lt/vardadieniai/).
