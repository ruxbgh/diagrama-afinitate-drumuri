# Diagrama afinității – Drumuri și poduri

Aplicație web live pentru exercițiul **Diagrama afinității**, destinată participanților la cursul *Managementul calității* pentru DRDP Timișoara.

**Link:** https://ruxbgh.github.io/diagrama-afinitate-drumuri/
**Zona formatorului:** https://ruxbgh.github.io/diagrama-afinitate-drumuri/?prof

## Cum funcționează
1. **Pregătire** – formatorul creează sesiunea (cod de 5 caractere), participanții intră cu numele.
2. **Scriere individuală** – fiecare notează cauze pe bilețele, cu cronometru (ideile celorlalți sunt ascunse).
3. **Grupare împreună** – toată echipa grupează bilețelele în categorii și le denumește, în timp real.
4. **Rezultat** – diagrama finală, export CSV (Excel).

Studiul de caz implicit: *Plombări care nu rezistă: degradări reapărute la mai puțin de o lună de la recepția lucrărilor, pe un drum național* – situație fictivă, poate fi modificată la crearea sesiunii.

Datele sunt stocate în Firebase Realtime Database, sub `afinitate-drumuri/`, separat de aplicațiile pentru sanitar și SMC.
