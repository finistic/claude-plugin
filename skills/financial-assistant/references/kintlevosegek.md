
# Kintlévőségek és behajtás

Cél: megmondani, mennyi pénz van kint, kinél, mióta, és kivel kezdje a felhasználó a behajtást.

## Munkafolyamat

1. Tisztázd a céget. A korosítás mindig a mai naphoz mér.
2. Kérdezd le a **kintlévőség korosítását** (vevői oldal), a cég egészére átváltva, ha több deviza van. Add tovább a Finistic minősítését (állapot, súlyosság, indoklás) átfogalmazás nélkül, a saját szavaiddal.
3. Kérdezd le a **lejárt, kifizetetlen számlákat** (számlaszám, partner, esedékesség, késés napokban), elég nagy limittel (pl. 50), hogy a teljes lista meglegyen. Ha a lista nem teljes, mondd meg. Az összesítő számot a korosításból vedd, ne a listából: a kettő másképp számol, és eltérhet.
4. Ha a felhasználó a partnerek fizetési szokására kíváncsi, vagy prioritást kér: **partnerelemzés** (ki hogyan fizet, mennyire függ tőle a forgalom). Mondd ki, hogy itt az összegek minden pénznem számláit tartalmazzák, kiállításkori árfolyamon.
5. **Prioritás:** a lejárt számlákat partnerenként csoportosítsd (egy partnernek több számlája is lehet), és rangsorold a partnereket a lejárt összeg és a legrégebbi késés szerint. Devizás számláknál a forintosított értéket használd, és mondd meg, hogy átszámított; ha a partnerelemzés szerint valaki rendszeresen későn fizet, jelezd. A rangsor indoklása egy-egy rövid mondat.
6. Ha a felhasználó kéri, készíts **fizetési emlékeztető-tervezetet** az `assets/fizetesi-emlekezteto.md` alapján, a lekérdezett számlaadatokkal. Partnerenként egy levél.
7. **A levél útja.** Mutasd meg a tervezetet, és várd meg, amíg a felhasználó véglegesíti a szöveget. Utána nézd meg, mi érhető el ebben a beszélgetésben, és ajánld fel:
   - **Finistic:** ha a Finistic kapcsolatban van levélküldő eszköz, kérdezd meg, kiküldje-e a Finistic a levelet.
   - **Más levelező alkalmazás:** ha a beszélgetésben más levelező alkalmazás is be van kötve (például Gmail / Google Workspace, Outlook / Microsoft 365), ajánld fel, hogy ott hozod létre piszkozatként, vagy ott küldöd ki. Alapból a piszkozatot ajánld; kiküldeni csak akkor, ha a felhasználó kifejezetten ezt kéri.
   - Ha mindkettő elérhető, mindkettőt ajánld fel, és a felhasználó választ. Ha egyik sem, a felhasználó másolja ki és küldi el.
   - **Címzett:** a felhasználótól, vagy a bekötött levelező alkalmazás névjegyei közül, a felhasználó megerősítésével. Címzettet ne találj ki. A Finistic a partnerek elérhetőségét nem adja át.
   - Egy levél egy partnernek szól, és csak a lekérdezett számlaadatok kerülhetnek bele.
   - **Küldés előtt** mondd meg egy mondatban a címzettet, a tárgyat és azt, hogy a végleges szöveg megy ki, és várd meg az igent.
   - Más alkalmazáson keresztül a partner neve és a számlaadatok annak a szolgáltatónak (például a Google-nek vagy a Microsoftnak) is eljutnak: ezt mondd meg a felhasználónak, és csak a kérésére használd.
   - Utána mondd meg, mi történt: piszkozat jött létre vagy a levél kiment, és melyik alkalmazásban. Hogy kiment, csak akkor mondd, ha az alkalmazás ezt visszaigazolta.

## Kimenet

- Első mondat: a teljes lejárt kintlévőség, pénznemmel, és a Finistic minősítése.
- Korosítási sávok kis táblázatban (1–15, 16–30, 31–60, 61–90, 90 nap felett: összeg, darab); ha a felület tudja, oszlopdiagramon is.
- „Kit hívj fel először” lista: legfeljebb 5 partner, partnerenként összeg, legrégebbi késés napokban, egy mondat indoklás.
- Felajánlás: emlékeztető-tervezet a listán szereplőknek, és ha elérhető, a piszkozat létrehozása vagy a kiküldés.

## Kerüld

- Ne nevezd a partnert „rossz fizetőnek”: írd le a tényt (átlagos késés, lejárt összeg).
- Ha a számlaérték és a késés összefüggése szóba kerül: együttjárás, nem ok.
- Ne állíts számlát fizetettre ebből a skillből magadtól; ha a felhasználó kéri, a számlakezelés (references/szamlakezeles.md) szabályai szerint, megerősítéssel.
