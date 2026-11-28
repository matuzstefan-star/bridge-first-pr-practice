# [A2 - Agent Pastile] Sesiunea din 2026-11-28: reminder pentru medicamente

## Cererea
Steffy ia multe medicamente și uneori nu mai știe dacă a luat sau nu o pastilă. A cerut un reminder.

## Ce s-a făcut
1. **Pagina „Pastilele mele”** (artefact privat): https://claude.ai/artifact/PjtMPWahcerTBK6LuR9GrK
   - Sursa: `pastile/pastilele-mele.html`.
   - Tab-ul **Azi**: dozele grupate pe Dimineața / La prânz / După-amiaza / Seara. O apăsare notează „Luat la HH:MM”. A doua apăsare oferă „Nu l-am luat” (anulare). Culori: albastru = acum, portocaliu = trecut de oră cu peste 60 de minute și neluat.
   - Tab-ul **Medicamente**: adăugare, modificare, ștergere (nume, doză, observație, una sau mai multe ore).
   - Tab-ul **Istoric**: ultimele 7 zile, cu ce a rămas neluat.
2. **Lista de medicamente**, salvată în baza paginii:
   - 08:00 Hepiflor, 1 capsulă
   - 08:00 Vitamina D, 1 doză
   - 12:00 Sevikar, 1 comprimat
   - 20:00 Fokusin, 1 capsulă
   - 21:00 Indometacin, 1 supozitor
3. **4 alarme zilnice în Google Calendar** (Europe/Bucharest), repetate zilnic fără sfârșit, notificare popup fix la oră, private, fără „ocupat”:
   - 08:00 💊 Hepiflor + Vitamina D
   - 12:00 💊 Sevikar
   - 20:00 💊 Fokusin
   - 21:00 💊 Indometacin supozitor
   - Fiecare alarmă are în descriere linkul spre pagină.

## Decizii
- Orele exacte le-a ales agentul, pentru că Steffy a spus doar „dimineața / la amiază / seara”. Indometacinul e la 21:00, separat de Fokusin (20:00).
- Datele paginii sunt în baza artefactului, la `pm/meds` (lista) și `pm/day-AAAA-LL-ZZ` (ce s-a luat în ziua respectivă). Regula: citește și scrie doar proprietarul. Asta permite agentului să citească și să modifice lista cu ArtifactData.
- Prima variantă salva datele în `data/users/<id>/`, unde agentul nu are acces. A fost schimbată în `pm/`, ca agentul să poată introduce lista.
- Pagina are și o copie de rezervă în browser (localStorage), pentru cazul în care baza nu răspunde.

## Incident (rezolvat)
- Conectarea la Google Calendar expirase și primele încercări de a crea alarmele au eșuat. După reconectare, Calendar a dispărut din sesiune. A apărut din nou abia după a doua reconectare, iar atunci alarmele s-au creat.

## Pași următori / de știut
- La o schimbare de oră, se modifică ÎN AMBELE locuri: pagina (`pm/meds`) și evenimentul din Calendar.
- Alarmele apar pe telefon doar dacă Google Calendar are notificările pornite. Prima alarmă: 2026-11-29 la 08:00.
- Pagina nu are imagine de previzualizare (se poate pune din meniul Share).
