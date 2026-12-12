# Huskeliste v1.0.0

Mobiltilpasset PWA, norsk språk, ingen byggesteg. Alle filer skal ligge i roten av et eget GitHub Pages-repository.

## Prøv lokalt
Pakk ut ZIP. Kjør `python -m http.server 8000` i mappen og åpne http://localhost:8000. Velg Prøv lokalt. Data lagres kun i nettleseren. Lokal prøve kan ikke synkroniseres eller deles; den overføres ikke automatisk til Firebase.

## Firebase
1. Opprett et eget Firebase-prosjekt på https://console.firebase.google.com/.
2. Registrer en Web app i Project settings. Kopier firebaseConfig-verdiene til `firebase-config.js` (ikke service account-nøkler).
3. Authentication > Sign-in method: aktiver Email/Password. Under Settings > Authorized domains, legg til GitHub Pages-domenet ditt (`DITT-BRUKERNAVN.github.io`) og eventuelt localhost for testing.
4. Firestore Database > Create database, velg region (gjerne europeisk). Start i production mode.
5. Firestore Database > Rules: erstatt innhold med `firestore.rules`, trykk Publish. Ikke bruk åpne testregler.
6. Opprett konto i appen, bekreft e-post via lenken fra Firebase, logg inn.
7. Deling: eier legger til medlemmets e-post i Lister > Administrer valgt liste > Inviter medlem. Medlemmet oppretter/bekrefter konto med samme e-post. Send appens URL selv; invitasjonen sender ikke e-post.

## GitHub Pages
Opprett repository, last opp alle filene i ZIP-roten (ikke ZIP-filen), velg Settings > Pages > Deploy from a branch > main > /(root). Åpne publisert URL. På iPhone: Safari > Del > Legg til på Hjem-skjerm.

## Test før deling
- Opprett to testkontoer, inviter den andre, sjekk at begge ser og kan endre oppgaver.
- Sjekk at en tredje konto ikke får tilgang, at medlem ikke kan endre eier/listenavn eller invitere, og at fjernet medlem mister servertilgang.
- Test årsskifte, uke 53, årlig oppgave planlagt i desember for neste år, avkrysning og gjenåpning.
- Test serie på flere ukedager, månedsslutt, flytting og sletting av en forekomst.
- Test på iPhone og PC, også frakoblet og etter ny tilkobling.

## Begrensninger
Firebase-konfigurasjon er blank med vilje. Firebase-regler, faktisk synkronisering, e-post og PWA-installasjon må testes i ditt miljø. Koden bruker separate dokumenter for oppgaver; samtidige endringer av samme dokument kan overskrive hverandre. Offline-cache av Firebase SDK ved helt frakoblet kaldstart er ikke garantert. Bruk kun på betrodde enheter; lokal Firestore-cache kan bli liggende etter utlogging. Eksport er JSON; import er ikke implementert. Pushvarsler, kalenderintegrasjon, vedlegg og underoppgaver er ikke inkludert. Serieendringer og listekopiering består av flere databaseoperasjoner og er ikke atomiske. Ingen automatiske e-postinvitasjoner.

Ved ny versjon, oppdater CACHE i sw.js og versjonsnummeret i app.js.
