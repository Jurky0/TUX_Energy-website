# Testni scenarij – Predogled naročila

**Avtor:** Gal Jurkošek  
**ID testa:** TS-02

## Namen

Preveriti, ali lahko neprijavljen uporabnik iz košarice odpre
predogled naročila in od tam stran za prijavo.

## Predpogoji

- Nameščen spletni brskalnik in internetna povezava.
- Odprta je stran https://jurky0.github.io/TUX_Energy-website/.
- Prijava in testni podatki niso potrebni.

## Koraki izvedbe

1. V navigacijskem meniju klikni **Košarica**.
2. Preveri besedilo pod naslovom.
3. Klikni povezavo **Predogled naročila**.
4. Preveri, ali so polja za dostavo in gumb **Potrdi naročilo** onemogočeni.
5. V besedilu nad obrazcem klikni povezavo **prijava**.
6. Preveri, ali sta prikazana obrazca Prijava in Registracija.

## Pričakovani rezultat

- Korak 2: izpiše se »Tvoja košarica je prazna.«
- Korak 4: polj ni mogoče izpolniti, gumba ni mogoče klikniti.
- Korak 6: odpre se stran »Prijava in registracija« z obema obrazcema.
