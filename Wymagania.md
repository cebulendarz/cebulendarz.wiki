Propozycja wymagań z podziałem na etapy/priorytety.

mvp1:
- Jako organizator mogę zaplanować nowe spotkanie podając: tytuł, -podsumowanie-, listę dostępnych terminów (data+godzina).
- Jako organizator mogę pobrać link do przyszłej edycji spotkania.
- Jako organizator mogę pobrać link dla uczestników (do zapisów na sloty).
- Jako uczestnik mogę obejrzeć stronę spotkania: organizatora, tytuł, podsumowanie, nie zajęte jeszcze sloty.
- Jako uczestnik mogę zapisać się na wybrany termin spotkania wybierając go z listy dostępnych terminów i podając swoje imię.
- System rezerwuje lock na termin/slot przed wyświetleniem okna "Podaj imię" przy rezerwacji slotu.
  - To powinno być spokojnie do ogrania na regułach firestore.
- System wygasza lock na termin/slot po upływie 15 minut.
  - Jeśli lock będzie zawierał datę to możemy to spokojnie ograć na ui i regułach firestore bez functions.

n2h:
- Generowanie zaproszenia (ical?) do pobrania od razu z widoku rezerwacji spotkania.
- Jako organizator/uczestnik mogę się zalogować do aplikacji via Slack.
- Jako organizator dostaję powiadomienie Slack o zapisie nowej osoby.
- Jako organizator mogę wysłać na Slack zaproszenia na spotkanie bezpośrednio z aplikacji.
- Jako uczestnik mogę zapisać się na spotkanie bezpośrednio z powiadomienia Slacka.
- Jako organizator mogę stworzyć konto i tworzyć spotkania jako konkretny użytkownik.
- System dodaje spotkania do publicznego kalendarza po zapisaniu się nowej osoby na konkretny slot spotkania.
- Jako uczestnik mogę stworzyć konto i zapisywać się na spotkania bez podawania imienia.
- Jako zalogowany organizator mogę przeglądać stworzone spotkania.
- Jako zalogowany organizator mogę archiwizować przeszłe spotkania.
- Jako zalogowany uczestnik mogę przeglądać spotkania na które jestem zapisany.

n2h bardziej:
- funkcjonalność planowania dogodnego terminu jak w doddle?