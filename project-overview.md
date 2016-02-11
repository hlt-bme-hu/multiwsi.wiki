This page is in Hungarian. English translation is planned just after the ACL submission 29 Feb. If you need it, please let us know, e.g. makrai.hlt@gmail.com

# módszerek a jelentések számának megállapítására

* (Gábor) egynyelvű szótárból venni 
* (Gábor) [többnyelvű szótárakkal](http://opus.lingfil.uu.se/) több célnyelvet nézve a forrásnyelvi szónak átlagosan hány fordítása van
* (Dávid és Marci) valamelyik [multi-prototype embeddinggel (MPE)](../multi-prototype-embeddings)
* (Dávid és Marci) különböző _k_ jelentésszámokkal _k_-uniform vagy max _k_ jelentést tartalmazó embedding tanítani, és azt vizsgálni, hogy a több jelentés jobban leírja-e az adatot

Az utóbbi kettő MPE-t is ad.

# további lépések

* egyértelműsítő cimkékkel ellátni egy korpuszt, például a _UMBC WebBase corpus_ t
* az egyértelműsített korpuszon sima embeddinget tanítani
* fordítási feladatban tesztelni, hogy MPE-k (az out-of-the-boxok is, de különösen a mienk: az uniformakból összevágott illetve az egyértelműsített korpuszon tanított) jobbak-e szófordításban, mint a simák

# egyéb

* [a poliszémiagráf nagyon nagy összefüggő komponenssel](https://svn.spraakdata.gu.se/kbc/public/web/workshop/papers/5.pdf)