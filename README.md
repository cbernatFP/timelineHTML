# Línia del temps

Joc web per ordenar esdeveniments en una línia del temps. Està pensat per a alumnes de 16 anys de l'Institut TIC de Barcelona. Tot el joc és un sol fitxer HTML, sense servidor: les preguntes van dins del codi.

- **Joc publicat:** https://claude.ai/artifact/M1PtcqkWAeCwBMa7vGp6o9
- **Llistat de targetes:** https://claude.ai/artifact/Ef2L1F7CyPMgarNuGwxeGS
- **Fitxer d'exemple:** `musica-segle-XXI.csv`

---

## 1. Com es juga

### Objectiu
Cada targeta és un esdeveniment amb un any amagat. Has de posar-la al lloc correcte de la línia del temps, entre l'esdeveniment anterior i el posterior.

### Desenvolupament d'una partida
1. La partida comença amb una targeta triada a l'atzar ja col·locada a la línia, amb l'any visible i en color gris.
2. A dalt apareix la targeta següent. Mostra la categoria, el títol i la descripció, però no l'any.
3. Col·loca-la a la línia (vegeu «Controls»).
4. Es revela l'any:
   - **Menta:** l'has posada bé.
   - **Vermell:** l'has posada malament. Es veu un moment on l'havies posat i després es mou sola al lloc correcte.
5. La targeta que acabes de col·locar porta l'etiqueta groga **NOU**.
6. Es repeteix fins a completar les tirades triades. En acabar, surt el resultat (encerts sobre el total) i el botó **Torna a jugar**.

Si dues targetes tenen el mateix any, qualsevol dels dos ordres compta com a correcte.

### Controls
| Acció | Ratolí | Teclat |
| --- | --- | --- |
| Col·locar arrossegant | Arrossega la targeta fins a la línia. Una barra de color indica on quedarà. | — |
| Col·locar per clics | Fes clic a la targeta i després clica el lloc de la línia. | — |
| Col·locar amb teclat | — | Selecciona la targeta (Tab) i prem **Enter**. Mou el lloc amb les **fletxes** i prem **Enter** per confirmar. **Esc** cancel·la. |
| Veure la descripció d'una targeta ja col·locada | Passa el ratolí per sobre. | — |

Quan tries el lloc amb el teclat, a sota s'indica entre quines dues targetes quedarà, per exemple: «Entre Pong (1972) i Pac-Man (1980)».

### Preparació de la partida
| Opció | Valors | Què fa |
| --- | --- | --- |
| Disposició de la línia | Fila / Serp | **Fila:** una sola fila amb desplaçament horitzontal. **Serp:** les files s'ajusten a l'amplada de la pantalla i van en ziga-zaga (una d'esquerra a dreta, la següent de dreta a esquerra). |
| Aparença | Fosc / Clar | Fons índigo grisós o fons blanc trencat. |
| Tirades per partida | 5, 10, 15, 20, 25, 30, 40 | Per defecte, 20. Si les categories triades tenen poques preguntes, la partida té menys tirades, perquè no se'n repeteixi cap. |
| Categories | Botons de categoria + «Totes» | Juga només amb les categories actives (en menta). N'ha de quedar almenys una amb 2 preguntes o més. |
| Preguntes pròpies | Carregar CSV | Afegeix una categoria nova des d'un fitxer (vegeu l'apartat 4). |

Si canvies les tirades o les categories abans de començar, el canvi s'aplica de seguida. Si la partida ja està en marxa, s'aplica a la partida següent, o quan premis **Nova partida**.

Les opcions de disposició, aparença, tirades i categories es guarden al navegador de cada jugador.

---

## 2. Especificacions

### Decisions de la versió 1
| Tema | Decisió | Més endavant |
| --- | --- | --- |
| Final de partida | Tirades configurables, 20 per defecte | — |
| Puntuació | Comptador d'encerts i errors | Rànquing |
| Contingut | Llista de targetes feta entre la docent i Claude, i fitxers CSV propis | — |
| Categories | Es poden triar abans de jugar | — |
| Errors | La targeta es mou al lloc correcte i es marca en vermell | — |
| Dispositius | Pantalla gran (ordinador), amb ratolí i teclat | Tàctil i mòbil |
| Mode Serp | El nombre de targetes per fila s'ajusta a l'amplada de la pantalla | — |

### Pantalla
- **Capçalera:** el títol «Línia del temps», amb una línia menta a sota, i un subtítol amb les categories.
- **Preparació de la partida:** un requadre amb el títol i una línia menta. Hi ha els controls de disposició, aparença, tirades i CSV, i a sota els botons de categoria amb el nombre de preguntes en joc.
- **Partida:** una secció amb el títol i una línia menta. Inclou:
  - Un marcador de tres caselles (Tirada, Encerts, Errors), cadascuna amb una vora menta a l'esquerra i la xifra gran.
  - El botó **Nova partida**.
  - La targeta actual, amb la categoria, el títol, la descripció i una ansa d'arrossegament (⋮⋮).
  - Una línia d'estat que diu si l'has encertat o no.
  - La línia del temps.
- **Targetes de la línia:** el títol a dalt i l'any a baix, en una franja de color. Tenen la vora de 3 px i les cantonades arrodonides, i una línia fina les connecta per darrere.

### Estil visual (imatge de l'Institut TIC)
Està basat en el full de càlcul «Resum de pràctiques · 2n curs».

- **Tipografia:** Lexend (Google Fonts). Títols i xifres en negreta.
- **Colors:**

| Ús | Color |
| --- | --- |
| Índigo (títols i anys) | `#2B2A9E` |
| Blau violeta (subtítols, categoria) | `#3B2BE0` |
| Menta (accents, encerts, línies de secció) | `#2EE8BB` |
| Gris clar (targeta inicial, caselles) | `#F1F1F1` |
| Groc (etiqueta NOU, indicador en mode fosc) | `#FFFF00` |
| Vermell suau (errors) | fons `#FDE2E2`, text `#B42318` |
| Fons en mode fosc | `#2F3157` |
| Fons en mode clar | `#F7F5F0` |

### Estats de les targetes
| Estat | Franja de l'any | Vora |
| --- | --- | --- |
| Targeta inicial | Gris clar | Gris |
| Col·locada bé | Menta clara | Menta |
| Col·locada malament | Vermell suau | Vermell |

### Dades
Les targetes són un array dins de l'HTML. Cada targeta té quatre camps: categoria, títol, descripció i any. Els anys abans de Crist es guarden en negatiu (-776) i es mostren com a «776 aC».

| Categoria | Targetes | Període |
| --- | --- | --- |
| Història | 40 (20 d'història antiga i 10 del segle XXI) | 2560 aC–2024 |
| Informàtica | 10 | 1843–2007 |
| Videojocs | 20 (10 de moderns) | 1958–2025 |
| Esports | 40 (10 del segle XX, 10 de totes les èpoques i 20 del segle XXI) | 776 aC–2024 |
| Drets socials | 20 | 1215–2014 |
| Música | 22 (segle XXI) | 2001–2024 |
| **Total** | **152** | |

El llistat complet, per categories i amb l'any, el títol i la descripció de cada targeta, és al document «Línia del temps — Llistat de targetes».

> Els anys es van posar de memòria. Cal revisar-los abans d'usar el joc a classe.

---

## 3. Regles de correcció
- Una posició és correcta si l'any de la targeta anterior és menor o igual que el de la targeta nova, i el de la targeta posterior és més gran o igual.
- Si la posició no és correcta, la targeta es mou després de totes les que tenen un any menor o igual. D'aquesta manera, la línia sempre queda ordenada.

---

## 4. Fitxers CSV de preguntes

### Format
- Codificació UTF-8.
- Tres columnes separades per **punt i coma**: `any;titol;descripcio`.
- La primera fila pot ser una capçalera: si no comença amb un any, el joc la salta.
- Els anys abans de Crist s'escriuen com a `-776` o com a `776 aC`.
- Els textos amb punt i coma s'han de posar entre cometes dobles.

```csv
any;titol;descripcio
2001;Arriba l'iPod;Apple llança el reproductor que permet portar mil cançons a la butxaca.
2017;Despacito;Luis Fonsi i Daddy Yankee publiquen el tema que bat rècords a YouTube.
```

### Càrrega
1. Prem **Carregar CSV** a «Preparació de la partida».
2. Escriu el nom de la categoria i tria el fitxer.
3. Marca o desmarca **Jugar només amb aquesta categoria**.
4. Prem **Carrega i juga**.

Comportament:
- Les files amb l'any incorrecte o sense títol no es carreguen, i el joc avisa de quantes n'ha descartat.
- Si carregues una categoria amb el mateix nom que una que ja existeix, les preguntes noves substitueixen les anteriors.
- Les preguntes carregades **no es guarden**: si es recarrega la pàgina, s'han de tornar a carregar. Per tenir-les sempre disponibles, s'han d'afegir al codi, com es va fer amb la categoria Música.

---

## 5. Pendent per a properes versions
- Rànquing de puntuacions.
- Suport per a pantalla tàctil i mòbil.
- Guardar les categories carregades des de CSV.
- Plegar la secció de preparació quan ja s'ha triat tot.
