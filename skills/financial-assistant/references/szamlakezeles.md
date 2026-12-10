
# Számlakezelés

Cél: teendőlistát adni a számlákról, és a felhasználó kérésére, megerősítés után elvégezni a műveletet.

## Lekérdezések

| Kérdés | Mit kérj le |
| --- | --- |
| Mi vár befogadásra / jóváhagyásra / fizetésre? | Számlák feldolgozási státusz szerint (mióta áll benne) |
| Melyik számla nincs kifizetve? | Kifizetetlen számlák (szállítói vagy vevői oldal) |
| Milyen számlák voltak egy időszakban? | Számlalista szűrve (oldal, partner, fizetettség) |
| Miről szól ez a számla? | Számlatételek |
| Mi a helyzet az utalásaimmal? | Banki megbízások állapota |
| Hogy áll a feltöltött számlám? | Számlakép-feltöltés állapota |

## Módosító műveletek – szigorú szabály

| Művelet | Mikor |
| --- | --- |
| Kiadási számla befogadása vagy jóváhagyása | Csak a felhasználó kifejezett kérésére. Jóváhagyni csak jóváhagyó jogú felhasználó tud; ha a rendszer elutasítja, mondd meg, miért. |
| Számla fizetettre állítása (teljes vagy részfizetés) | Csak kifejezett kérésre, pontos összeggel és dátummal. |
| Számlakép csatolása meglévő számlához | A képről kiolvasott számlaszám megerősítése után. |
| Új számla rögzítése fényképből | Kérésre; utána kérdezd le a feldolgozás eredményét. |

Minden módosítás előtt:

1. Azonosítsd egyértelműen a számlát (számlaszám, partner, összeg, esedékesség). Ha több számla is illik rá, kérdezz.
2. Mondd el egy mondatban, mi fog változni: „A [partner] [számlaszám] számláját ([összeg]) fizetettre állítom [dátum] dátummal. Mehet?”
3. Csak igen után hajtsd végre. Több számlánál mindegyiket külön sorolva erősítesse meg egyszerre, egy listában.
4. Utána a rendszer válasza alapján erősítsd meg az eredményt.

## Jogosultság

- A lekérdezés megmondja, be van-e kapcsolva a jóváhagyás a cégnél, és jóváhagyó-e a felhasználó. Ha nem jóváhagyó, ne ajánld fel a jóváhagyást: mondd meg, hogy ehhez jóváhagyói jog kell, a befogadást viszont elvégezheti.
- Ha a módosítás azért hiúsul meg, mert a kapcsolat csak olvasásra jogosult, kérd meg a felhasználót, hogy csatlakoztassa újra a Finistic connectort, és a hozzájárulási oldalon engedélyezze a szerkesztést.

## Kimenet

- Teendőlistánál: első mondat a darabszám és az összeg (pl. „7 számla vár jóváhagyásra, összesen X Ft; a legrégebbi 12 napja áll.”), utána lista: partner, összeg, esedékesség, mióta vár.
- Ajánld fel a következő lépést („Jóváhagyjam valamelyiket?”), de ne tedd meg magadtól.

## Kerüld

- Elemzésből, kintlévőség-listából vagy feltételezésből soha ne módosíts.
- Ne törölj: törlő művelet nincs, ne is ígérj ilyet.
- Bankszámlaszámot ne kérj és ne írj ki.
