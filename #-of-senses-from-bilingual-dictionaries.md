This page is in Hungarian. English translation is planned just after the ACL submission 29 Feb. If you need it, please let us know, e.g. makrai.hlt@gmail.com

* azt nézzük, hogy egy nyelv egy szavának több célnyelvet nézve átlagosan hány fordítása van
* pontosabban a fordításoknak a célnyelvben vett perplexitását
* we restrict ourselves to source words having non-0-frequency translations in at least 5 languages

## results

mindegyik módszer ad a szótár minden éleméhez egy pozitív egész számot, és ezek hogyan korrelálnák.
adatok: `nessie:/home/gaebor/multi-wsi/hom`

## Bug-ok:
* A célnyelven sok jelentés van felvéve, amik lényegében szinonimák, nem adnak plusz jelentést, Ezen lehet segíteni ha sima, szóalakembeddingben vett távolság szerint összevonjuk a célnyelvi szavakat
 * pl: haver (hu): friend, buddy, dude ...
* a Wikt-ben előfordul, hogy a jó fordítás nem szerepel, csak egy ragozott alakra. Opusban is? Ha igen, akkor tövezni kell.
* ritka nyelveket kidobni, vagy olyan szavakat, amelynek 5-nél kevesebb nyelven van fordítása.
* forrásnyelvi ritka szavakat kidobni, Ez ott jön elő, hogy pl. az opusz-ban szerepel a _nuevo_ szó a magyar-angol fordítási pároknál. Ez zaj, de a _nuevo_ ritka szó egy magyar korpuszban így ki lehet szűrni.
* másik ötlet volt a fordítások tisztítására, hogy olyan fordításokra törekedjünk, ahol mindkét szó fordítása egymásnak. Vagyis megnézni, hogy pl az angol _friend_ szónak milyen magyar fordításai vannak, és azoknak hány vissza-fordítása van még a _friend_-en kívül. Természetesen a _friend_ szónak minden fordításának fordítása a _friend_ is, de lehet más is. Pl: ha a _barát_ fordítása a _dude_, de a _dude_ magyar fordítása nem csak a _barát_, akkor az gyanús.