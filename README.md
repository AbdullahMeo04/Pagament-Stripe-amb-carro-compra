# Recurs 0488 – Creació d'una botiga en línia amb Stripe

## Descripció del projecte

Aquest projecte consisteix a desenvolupar una aplicació web de comerç electrònic utilitzant React, Node.js i Stripe.

L'aplicació parteix d'una botiga inicial que només permetia comprar un producte i evoluciona cap a un sistema amb un catàleg de sis articles i una cistella de compra completa.

L'usuari podrà seleccionar diferents productes, modificar-ne les quantitats, eliminar articles i consultar el cost acumulat de la compra. Les dades es conservaran al navegador gràcies a `localStorage`.

El procés finalitzarà amb la connexió a Stripe Checkout, que permetrà tramitar el pagament de tots els articles seleccionats en una mateixa operació.

Totes les operacions es duran a terme en l'entorn de proves de Stripe, sense efectuar transaccions econòmiques reals.

## Contingut de l'activitat

L'exercici està format per 25 fragments de codi que cal completar per aconseguir que totes les funcionalitats de la botiga funcionin correctament.

Els espais pendents estan identificats amb comentaris i crides com `forat(xx)`. Cada comentari proporciona una indicació sobre la instrucció que s'ha d'incorporar.

La distribució del treball és la següent:

| Fitxer | Forats | Tasques principals |
|---|---|---|
| `servidor.mjs` | 01–12 | Configuració del servidor, gestió del catàleg, validació de dades i connexió amb Stripe. |
| `src/useCarro.ts` | 13–19 | Creació de la lògica de la cistella i emmagatzematge de les dades. |
| `src/App.tsx` | 20, 23, 24 | Obtenció dels productes i gestió de les peticions de compra. |
| `src/components/TargetaProducte.tsx` | 21 | Acció per afegir productes. |
| `src/components/Carro.tsx` | 22 | Càlcul de l'import total. |
| `src/components/PantallaResultat.tsx` | 25 | Gestió de la resposta de Stripe i neteja de la cistella. |

## Funcionament de l'aplicació

El procés de compra es divideix en diferents fases:

1. La pàgina web sol·licita al servidor la informació dels sis productes disponibles.
2. L'usuari selecciona els articles que vol comprar i els incorpora a la cistella.
3. Les modificacions de la cistella es guarden automàticament al `localStorage`.
4. Quan l'usuari decideix comprar, la web envia al servidor els identificadors dels productes i les quantitats.
5. El servidor valida les dades, recupera els preus oficials del seu catàleg i crea una sessió de Stripe Checkout.
6. L'usuari completa el pagament a la plataforma Stripe.
7. Quan torna a la botiga, el servidor consulta l'estat de la sessió per confirmar si el pagament s'ha realitzat.
8. Si Stripe confirma l'operació, la cistella queda buida i es mostra el resultat de la compra.

## Requisits previs

Per poder executar el projecte correctament, cal disposar de:

- Node.js 20 o una versió superior.
- npm per instal·lar les dependències.
- Una clau secreta de proves de Stripe (`sk_test_...`).
- El codi font del projecte.
- Un editor de codi, preferiblement Visual Studio Code.

La clau de Stripe es pot obtenir des del panell de desenvolupadors, a l'apartat **Developers > API keys**.

## Instal·lació i configuració

Abans d'iniciar l'aplicació, cal preparar les variables d'entorn.

Primer, crea una còpia del fitxer de configuració:

```bash
cp .env.example .env
```

A continuació, obre `.env` i introdueix la clau secreta:

```env
STRIPE_SECRET_KEY=sk_test_...
```

Instal·la els paquets necessaris:

```bash
npm install
```

Finalment, posa en marxa l'aplicació:

```bash
npm run dev
```

En sistemes Windows també es pot utilitzar el fitxer `arrenca.bat`, que automatitza la configuració inicial i l'execució del projecte.

Els serveis s'iniciaran als ports següents:

- Servidor: `localhost:3001`
- Aplicació React: `localhost:5173`

Per visualitzar la botiga, accedeix a:

`http://localhost:5173`

## Completar els fragments pendents

El projecte incorpora un sistema d'avisos que permet identificar les parts del codi que encara no estan implementades.

Quan falta completar algun exercici, apareix una notificació a la interfície web o un missatge a la terminal del servidor.

Després de modificar un fragment, només cal desar el fitxer perquè el sistema actualitzi automàticament l'aplicació.

Els fitxers següents s'han de conservar sense modificacions:

- `forat.mjs`
- `src/forat.ts`

Es recomana començar pels exercicis del servidor (01–12) i continuar amb els components de React (13–25).

## Comprovacions amb Stripe

Per verificar que el sistema de pagament funciona, es poden utilitzar les targetes de prova proporcionades per Stripe.

| Targeta de prova | Resultat esperat |
|---|---|
| `4242 4242 4242 4242` | Compra acceptada. |
| `4000 0025 0000 3155` | Sol·licita autenticació 3D Secure. |
| `4000 0000 0000 9995` | Operació rebutjada. |

Es pot introduir qualsevol data de caducitat futura i qualsevol CVC de tres dígits.

## Normes de seguretat

Durant el desenvolupament s'han de tenir presents quatre consideracions:

**Credencials:** la clau secreta de Stripe només pot estar al servidor i dins del fitxer `.env`. No s'ha d'exposar al codi del client ni compartir-la públicament.

**Preus:** els imports dels productes es gestionen des del servidor. El navegador únicament comunica els productes seleccionats i les seves quantitats.

**Validació dels pagaments:** la confirmació d'una compra s'ha de fer consultant directament Stripe des del backend. La presència d'un identificador a l'adreça web no garanteix que el pagament sigui correcte.

**Emmagatzematge:** la cistella utilitza `localStorage` per conservar la informació encara que es tanqui o es torni a carregar la pàgina.

## Criteris per considerar acabat el projecte

L'activitat estarà completada quan els 25 fragments de codi estiguin implementats i es puguin realitzar correctament les operacions següents:

- Visualitzar el catàleg complet.
- Incorporar productes a la cistella.
- Augmentar i disminuir les unitats.
- Suprimir articles individuals.
- Eliminar tot el contingut de la cistella.
- Calcular el nombre d'unitats i el preu final.
- Mantenir les dades després de recarregar la pàgina.
- Accedir a Stripe Checkout per pagar tota la compra.
- Verificar el resultat de la transacció.
- Buidar la cistella únicament quan el pagament hagi estat confirmat.

**Resultat esperat:** una aplicació de botiga en línia funcional que integri la gestió de productes, una cistella persistent i un sistema de pagament segur mitjançant Stripe en mode sandbox.