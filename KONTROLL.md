# CI kontrollimine

## Katsete tulemused

| Katse | Oodatav tulemus | Tegelik tulemus | Selgitus |
|---|---|---|---|
| Korrektne programm | CI õnnestub | Success | Programm ja automaattestid töötavad korrektselt. |
| Süntaksiviga | CI ebaõnnestub | Failure | Python tuvastab koodis süntaksivea. |
| Käitusaegne viga | CI ebaõnnestub | Failure | Programmi käivitamisel tekib viga, näiteks nulliga jagamine. |
| Loogikaviga | CI ebaõnnestub, kui test kontrollib viga | Failure / Success | Programm annab vale tulemuse. Viga leitakse ainult vastava automaattesti olemasolul. |

## Järeldus

GitHub Actions kontrollib automaatselt programmi pärast muudatuste üleslaadimist GitHubi.

CI suudab tuvastada süntaksi- ja käitusaegseid vigu. Loogikavigade leidmine sõltub automaattestide olemasolust ja kvaliteedist.

CI edukas läbimine ei tähenda alati, et programm on täiesti vigadeta.