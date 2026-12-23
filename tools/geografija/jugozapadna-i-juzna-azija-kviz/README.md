# Jugozapadna i Južna Azija — države i glavni gradovi

Nema karta sa 26 država, po školskom spisku pojmova „Jugozapadna i Južna Azija” (isti redosled i isti
glavni gradovi). Izgled i rad su isti kao u `../evropa-kviz/`.

- Učenik prevlači državu na kartu. Kad pogodi, država se oboji i u fioci se otvori pitanje o
  glavnom gradu. Grad se na karti vidi tek posle odgovora.
- Druga dva pitanja i bonus postoje u bazi znanja, ali ih kviz ne koristi: `samo_glavni_grad: true` u
  `spec.yaml`. Ko obriše taj red, vraća sva tri pitanja i bonus (tada treba vratiti i tekstove).
- **Kina** (broj 0) nije na spisku: služi samo za uvodni demo.
- **Kolombo, Jerusalim, Sana:** kviz prati školski spisak; napomene su u `shared/znanje/{slug}/index.md`.

## Kako se regeneriše

    python3 make.py

Pravi `index.html`, `radna.pdf` (prazni krugovi i crte za glavne gradove) i `resenja.pdf`.
Zavisnosti: `pip install pyyaml matplotlib numpy`. Opisi i pitanja su u `shared/znanje/{slug}/`.
