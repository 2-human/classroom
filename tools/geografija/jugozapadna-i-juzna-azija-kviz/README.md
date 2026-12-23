# Jugozapadna i Južna Azija — države i glavni gradovi

Nema karta sa 26 država, po školskom spisku pojmova „Jugozapadna i Južna Azija” (isti redosled i isti
glavni gradovi). Izgled i rad su isti kao u `../evropa-kviz/`.

- **Učenje:** učenik prevlači državu na kartu; greška otkriva po jedan hint. Kad pogodi, država se
  oboji, pojavi se glavni grad i otvori se opis.
- **Test:** posle tačnog mesta idu tri pitanja (prvo je uvek glavni grad) i bonus. Glavni grad se na
  karti vidi tek posle odgovora na prvo pitanje.
- **Kina** (broj 0) nije na spisku: služi samo za uvodni demo.
- **Kolombo, Jerusalim, Sana:** kviz prati školski spisak; napomene su u `shared/znanje/{slug}/index.md`.

## Kako se regeneriše

    python3 make.py

Pravi `index.html`, `radna.pdf` (prazni krugovi i crte za glavne gradove) i `resenja.pdf`.
Zavisnosti: `pip install pyyaml matplotlib numpy`. Opisi i pitanja su u `shared/znanje/{slug}/`.
