Welcome to the TanulmanyiRendszer wiki!

Tanulmányirendszer
## Alap funkciók:
* Hallgatók eredményeinek nyilvántartása
* Oktatók adatainak nyilvántartása
* Tantárgyak nyilvántartása

## Szerepkörök:
* Adminisztrátor:
** Oktatók és hallgatók felvétele, eredményeik szerkesztése (Rendelkezik: Név)
* Oktató:
** Saját tárgy adatainak szerkesztése, ezekből a vizsgák kiírása, vizsgázók eredményeinek beírása. Statisztikák lekérése: átlagok, hallgatók száma stb. (Rendelkezik: Név, oktatott tárgyak)
* Diák:
** Vizsgajelentkezés, saját eredmények (tárgyanként, ill. átlag) lekérés, tárgyinformációk lekérése (Rendelkezik: Név, életkor, tárgyak és érdemjegyek)

A feladat egy grafikus felület készítése, ahol be lehet jelentkezni oktató, diák vagy adminisztrátorként és a szerepköröknek megfelelően lehet elérni és használni a vizsga eredmény nyilvántartó rendszer funkcióit.
Minden adatot egy SQL adatbázisban tároljunk el.
A tantárgyak rendelkezzenek névvel, kreditértékkel, rövid szöveges leírással és oktatóval.