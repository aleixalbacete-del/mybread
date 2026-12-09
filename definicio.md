### Definició del Sistema MyBread

#### Definició resumida del sistema

MyBread és un sistema amb l’objectiu de digitalitzar una fleca tradicional.

Aquest sistema permet als clients consultar els productes disponibles, fer comandes anticipades, seleccionar una hora de recollida i pagar en línia o també escollir pagar a la botiga.

També hi ha un apartat per als treballadors, que tenen un panell de gestió intern per controlar les comandes, l’estoc, els productes i les vendes.

Tindrà funcions per reduir el malbaratament alimentari, com ofertes d’última hora, anàlisi de vendes (per tindre una previsió per al següent dia o setmana, o saber a quina hora treure més quantitat d’un producte), i també fidelització dels clients.

L’objectiu amb MyBread és millorar l’organització de la fleca, agilitzar l’atenció dels clients i optimitzar la gestió dels productes.


#### La composició

| Component | Tipus | Funció |
| --- | --- | --- |
| Servidor web públic | Software | Una botiga online. Mostra el catàleg i permet fer comandes i reserves |
| Aplicació mòbil de clients | Software | Semblant a la web, però en aplicació mòbil. Aquí també hi ha registre d’usuari i ofertes |
| Servidor backend | Software | Gestiona la lògica de la fleca i les comandes |
| Aplicació de gestió interna | Software | Els treballadors poden gestionar la fleca |
| Sistema de base de dades | Software | Emmagatzema els clients, els productes, les comandes i l’estoc |
| Sistema de promocions | Software | Gestiona les ofertes d’última hora |
| Sistema d’estadístiques | Software | Analitza les vendes i la demanda |
| Sistema de fidelització | Software | Gestiona els punts, cupons i recompenses del client |
| Sistema de còpies de seguretat | Software | Fa còpies de seguretat de la base de dades |
| Allotjament al núvol | Cloud | Allotja la web pública de MyBread, amb un domini perquè hi puguin accedir els clients |
| Servidor local | Hardware | Allotja els serveis interns de la fleca |
| Ordinadors de la fleca | Hardware | Permeten als treballadors accedir al panell |
| Lector de codis QR | Hardware | Permet als treballadors escanejar el codi QR de les comandes de recollida |

Usaríem MySQL per a les bases de dades. La pàgina web amb HTML i CSS, i una arquitectura que connecti el servidor públic al núvol amb el backend local.

*És el que tenim pensat ara, a l’inici del projecte. Ens obrim a canvis per a una millor gestió i facilitat més endavant.*


#### Estructura

El sistema el dividirem en dues parts:

**Part pública (núvol):**

Això permet als clients accedir a la botiga online, consultar els productes i fer comandes.

**Part interna (local):**

Permet als treballadors gestionar les comandes, l’estoc, els productes, les promocions i les estadístiques.

Aquestes dues parts han d’estar connectades perquè la informació es vagi actualitzant constantment.

##### Relació entre els components que volem posar

| Origen | Destí | Relació |
| --- | --- | --- |
| Aplicació web | Servidor web | Consulta del catàleg i accés a la botiga |
| Servidor web | Backend | Enviament de peticions i comandes |
| Backend | Base de dades | Consulta i actualització de les dades |
| Panell intern | Backend | Gestió de les comandes, l’estoc i els productes |
| Backend | Sistema de promocions | Actualització de les ofertes |
| Backend | Sistema d’estadístiques | Processament de les vendes |
| Backend | Sistema de fidelització | Gestiona els punts i les recompenses |
| Base de dades | Sistema de còpies | Fa còpies de seguretat de la informació |

Hi ha dos tipus d’interaccions:

**Internes:**

Les comunicacions entre el backend, la base de dades, el sistema de promocions, les estadístiques i les còpies de seguretat.

**Internes i externes:**

El servidor web públic rep peticions dels clients i es comunica amb el backend. El panell intern permet als treballadors interactuar amb el sistema.


#### Entorn

##### Actors principals

| Actor | Funció |
| --- | --- |
| Client | Consulta productes, fa comandes, programa recollides i consulta recompenses |
| Treballador | Prepara comandes, escaneja codis QR i actualitza l’estoc |
| Administrador | Gestiona productes, preus, treballadors, promocions i estadístiques |
| Sistema de pagament TPV | Permet pagar físicament a la botiga |
| Passarel·la de pagament | Permet pagar en línia |

![Definició del sistema](img/SisemaMybread.png)
