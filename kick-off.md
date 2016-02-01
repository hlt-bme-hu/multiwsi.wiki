# módszerek a jelentések számának megállapítására

* egynyelvű szótárból venni
* [többnyelvű szótárakkal](http://opus.lingfil.uu.se/) több célnyelvet nézve a forrásnyelvi szónak átlagosan hány fordítása van
* valamelyik [multi-prototype embeddinggel (MPE)](../multi-prototype-embeddings)
* különböző _k_ jelentésszámokkal _k_-uniform vagy max _k_ jelentést tartalmazó embedding tanítáani, és azt viszgálni, hogy a több jelentés jobban leírja-e az adatot

Az utóbbi kettő MPE-t is ad.

# további lépések

* egyértelműsítő cimkékkel ellátni egy korpuszt, például a UMBC WebBase corpust
* az egyértelműsített korpuszon sima word2vec-kel embeddinget tanítani
* fordítási feladatban tesztelni, hogy MPE-k (az out-of-the-boxok is, de különösen a mienk (az uniforrmakból összevágott illetve az egyértelműsített korpuszon tanított) jobbak-e szófordításban, mint a simák

# egyéb

* [a poliszémiagráf nagyon nagy összefüggő komponenssel](https://svn.spraakdata.gu.se/kbc/public/web/workshop/papers/5.pdf)