# DesignLaboratory2026
Microcontroller-based PWM controller for a 12 V server fan with OPC server integration. Developed for the Design Laboratory course.
## Aktualne cele projektowe

- [x] Pozyskanie elementów niezbędnych do budowy prototypu.
- [X] Uruchomienie i przetestowanie sterowania pojedynczym wentylatorem za pomocą PWM.
- [X] Realizacja pomiaru rzeczywistej prędkości obrotowej wentylatora.
- [X] Uruchomienie i weryfikacja pomiaru temperatury za pomocą pojedynczego termistora.
- [X] Implementacja i przetestowanie pojedynczej pętli sprzężenia zwrotnego.
- [ ] Rozbudowa prototypu do dwóch niezależnych kanałów sterowania i pomiaru temperatury.
- [X] Implementacja komunikacji szeregowej przez USB.
- [ ] Implementacja funkcji after-cooling oraz obsługi stanów alarmowych.
- [ ] Opracowanie aplikacji do zdalnego monitorowania i sterowania za pomocą Wi-Fi.
- [ ] Implementacja funkcji rejestrowania danych pomiarowych oraz ich eksportu do pliku CSV.
- [ ] Realizacja wizualizacji przebiegów temperatury i prędkości obrotowych wentylatorów w czasie rzeczywistym.
- [ ] Wykonanie konstrukcji mechanicznej mocującej wentylatory.
- [ ] Przeprowadzenie testów kompletnego systemu chłodzenia.

## Postępy prac
### Tydzień 9–15 listopada 2026 r.
Opracowano wstępną koncepcję układu chłodzenia płytki, uwzględniając rozmieszczenie wentylatorów i czujników oraz sposób sterowania obrotami. Dobrano główne elementy prototypu oraz przygotowano schemat połączeń i orientacyjny kosztorys.
### Tydzień 16-22 listopada 2026 r.
W tym tygodniu nie były prowadzone żadne prace nad projektem
### Tydzień 23-29 listopada 2026 r.
Zmodyfikowano koncepcję układu pomiarowego, rezygnując z dodatkowego przetwornika ADC na rzecz wykorzystania trzech wejść analogowych dostępnych w Raspberry Pi Pico 2 WH. Ograniczono liczbę termistorów do trzech oraz ustalono ich rozmieszczenie na radiatorach chłodzonych elementów. Doprecyzowano założenia projektowe, dobrano konkretne modele komponentów oraz przygotowano szczegółową listę elementów wraz z kosztorysem i linkami do ofert.
### Tydzień 30 listopada - 6 grudnia 2026 r.
Dopracowano ostateczną koncepcję systemu chłodzenia oraz określono sposób realizacji poszczególnych funkcjonalności. Opracowano kompletny schemat elektryczny układu w środowisku KiCad. Obecnie oczekuje się na pozyskanie elementów niezbędnych do rozpoczęcia budowy prototypu, jego uruchomienia oraz testowania oprogramowania.
### Tydzień 7-13 grudnia 2026 r.
Zamówiono i odebrano elementy elektroniczne niezbędne do budowy prototypu. Obecnie oczekuje się na dostarczenie wentylatorów. Rozpoczęto również pierwsze prace nad aplikacją umożliwiającą zdalne monitorowanie parametrów oraz sterowanie układem chłodzenia za pośrednictwem Wi-Fi.
### Tydzień 14-20 grudnia 2026 r.
Zmontowano i uruchomiono prototyp pojedynczego kanału sterowania wentylatorem Fury SAI S12 PWM. Zweryfikowano poprawność działania układu tranzystorowego z BC547B, sterowania sygnałem PWM o częstotliwości 25 kHz, pomiaru rzeczywistej prędkości obrotowej oraz pomiaru temperatury za pomocą termistora NTC.
Zaimplementowano dwa tryby pracy: ręczny, umożliwiający zmianę wypełnienia PWM za pomocą poleceń przesyłanych przez port szeregowy, oraz automatyczny, wykorzystujący sprzężenie zwrotne od temperatury. Przeprowadzono testy reakcji układu na zmianę temperatury, odłączenie czujnika, zatrzymanie i ponowny rozruch wentylatora. Wszystkie przeprowadzone testy zakończyły się pozytywnie.
Zmierzony pobór prądu wentylatora przy napięciu zasilania 12 V i wypełnieniu PWM równym 100% wyniósł 140 mA. Zakończono weryfikację sprzętową pojedynczego kanału sterowania, co umożliwia rozpoczęcie prac nad rozbudową prototypu oraz pozostałymi funkcjonalnościami systemu.
