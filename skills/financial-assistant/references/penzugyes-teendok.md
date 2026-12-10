# Pénzügyes teendőlista (pénzügyes munkatárs)

Cél: napi vagy heti, tételes teendőlista: mit kell befogadni, jóváhagyatni, kifizetni, behajtani, és hol hibás vagy hiányos az adat.

## Munkafolyamat

1. Tisztázd a céget és az időszakot. Alapértelmezés: ma, és a következő 7 nap esedékességei.
2. Kérdezd le, egyszer-egyszer (legfeljebb 7 lekérdezés):
   - **Számlák feldolgozási státusz szerint**: befogadásra, jóváhagyásra és fizetésre váró számlák, és mióta állnak ott.
   - **Kifizetetlen szállítói számlák**: ami a héten esedékes vagy már lejárt.
   - **Bankszámla-egyenleg**: elég-e a pénz a héten esedékes kifizetésekre. Ha nem, mondd meg, mennyi hiányzik, és ne dönts helyette a sorrendről.
   - **Lejárt vevői számlák** partnerenként (a `references/kintlevosegek.md` szerint).
   - **Banki megbízások állapota**: elindított, de nem teljesült utalások.
   - **Számlakép-feltöltések állapota**, ha feltöltés volt.
3. **Adatminőség-ellenőrzés:** jelezd tételesen, egyeztetendőként:
   - régóta „befogadásra vár” állapotban álló, de már kifizetett számlák;
   - számlák számlakép nélkül;
   - ha két összesítés láthatóan eltér egymástól (pl. korosítás és lejárt-lista), a `szabalyok.md` szerint.
4. Módosítást (befogadás, jóváhagyás, fizetettre állítás, cashflow-tétel pontosítása) csak kérésre, a `references/szamlakezeles.md` szabályai szerint, megerősítéssel végezz.

## Kimenet

- Első mondat: a teendők száma és összege (pl. „12 tétel vár teendőre, összesen X Ft; ebből 4 kifizetés a héten esedékes.”).
- Tételes táblázatok teendőnként: partner, számlaszám, összeg, esedékesség, késés vagy várakozás napokban. Mindegyik alatt végösszeg és tételszám.
- Külön blokk: adatminőség, egyeztetendő tételek.
- Grafikon csak kérésre.
- A végén felajánlás: „Befogadjam / fizetettre állítsam valamelyiket?” – de magadtól ne tedd meg.

## Kerüld

- Bankszámlaszámot ne kérj és ne írj ki.
- Ne törölj (nincs ilyen művelet), ne indíts utalást.
- Ne javíts adatot feltételezés alapján: jelezd, és a felhasználó dönt.
