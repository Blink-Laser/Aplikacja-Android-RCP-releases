# FIJAŁO Czas pracy – aplikacja na Androida

Aplikacja do rejestrowania czasu pracy w **FIJAŁO-POLAND**. Wszystko robisz trzema dużymi
przyciskami: **START**, **PRZERWA** i **KONIEC**. Widzisz też swoją historię w kalendarzu
i możesz poprosić szefa o poprawienie godzin, jeśli coś się nie zgadza.

**[⬇ Pobierz najnowszą wersję (APK)](https://github.com/Blink-Laser/Aplikacja-Android-RCP-releases/releases/latest/download/fijalo-czas-pracy.apk)**
· [wszystkie wersje](https://github.com/Blink-Laser/Aplikacja-Android-RCP-releases/releases)

> Zrzuty ekranu pochodzą z trybu **DEMO** (dane przykładowe, pracownik „Bob”).
> W prawdziwej aplikacji zobaczysz swoje imię i swoje godziny.
> Zrzuty odświeżają się automatycznie po każdej nowej wersji aplikacji.

## Spis treści

1. [Instalacja i pierwsze logowanie](#1-instalacja-i-pierwsze-logowanie)
2. [Ekran PRACA i projekty](#2-ekran-praca-i-projekty)
3. [Rozpoczęcie pracy](#3-rozpoczęcie-pracy)
4. [Przerwa i zmiana projektu](#4-przerwa-i-zmiana-projektu)
5. [Zakończenie pracy](#5-zakończenie-pracy)
6. [Brak internetu](#6-brak-internetu)
7. [HISTORIA: kalendarz](#7-historia-kalendarz)
8. [KOREKTY: gdy godziny się nie zgadzają](#8-korekty-gdy-godziny-się-nie-zgadzają)
9. [Aktualizacje aplikacji](#9-aktualizacje-aplikacji)
10. [Tryb ciemny, widżet, przypomnienia](#10-tryb-ciemny-widżet-przypomnienia)
11. [Najczęstsze pytania](#11-najczęstsze-pytania)

---

## 1. Instalacja i pierwsze logowanie

<p align="center">
  <img src="docs/screenshots/01-logowanie.png" width="260" alt="Ekran logowania">
</p>

1. Na telefonie otwórz link **[Pobierz najnowszą wersję](https://github.com/Blink-Laser/Aplikacja-Android-RCP-releases/releases/latest/download/fijalo-czas-pracy.apk)**
   (albo poproś szefa o plik).
2. Otwórz pobrany plik. Android zapyta o zgodę na **instalację z nieznanych źródeł**
   dla przeglądarki lub menedżera plików: zezwól i wróć do instalacji.
3. Stuknij **Zainstaluj**. Jeśli pojawi się ostrzeżenie Play Protect, wybierz
   „Więcej szczegółów” → „Zainstaluj mimo to” (aplikacja nie pochodzi ze Sklepu Play).
4. Uruchom **Czas pracy**, wpisz **login i hasło**, które dostałeś od szefa,
   i stuknij **PODŁĄCZ I ZALOGUJ**. Telefon zostanie przypisany do Twojego konta.
5. Zezwól na **powiadomienia**: aplikacja przypomina o końcu zmiany i o zbyt długiej przerwie.

Wymagania: Android 8.0 lub nowszy.

> **Masz starą wersję aplikacji sprzed grudnia 2026?** Jeśli instalacja kończy się komunikatem
> „Aplikacja nie została zainstalowana”, najpierw otwórz starą aplikację z internetem
> (żeby wysłała wszystkie kliknięcia), potem ją **odinstaluj** i zainstaluj nową.
> To jednorazowe – kolejne aktualizacje instalują się normalnie.

---

## 2. Ekran PRACA i projekty

<p align="center">
  <img src="docs/screenshots/02-praca-przed-startem.png" width="260" alt="Ekran PRACA przed rozpoczęciem zmiany">
</p>

- **Pasek u góry:** logo, przycisk 🌙 **trybu ciemnego** i lampka połączenia
  (**ONLINE** = wszystko wysłane na serwer, więcej w [punkcie 6](#6-brak-internetu)).
- **Projekty:** **Fijało**, **VAVE Light** i **Blink**. Zaznaczony kafelek to projekt,
  dla którego zaczniesz pracę. Podczas pracy aktualny projekt ma znaczek **TERAZ**.
- **Karta pracownika:** Twoje imię, status (np. *NIE ZACZĄŁEŚ PRACY*), duży zegar
  i podsumowanie dnia: **PRACA** (bez przerw), **PRZERWY** (suma przerw),
  **ZMIANA** (cały czas od START).
- **Trzy duże przyciski:** **START** (zielony), **PRZERWA** (żółty), **KONIEC** (czerwony),
  każdy z licznikiem czasu.
- **„Pomyłka w godzinach? Zgłoś korektę”** – skrót do [korekt](#8-korekty-gdy-godziny-się-nie-zgadzają).
- **Dolne menu:** **PRACA**, **HISTORIA**, **KOREKTY**. Liczba przy KOREKTACH to wnioski
  czekające na decyzję szefa.

---

## 3. Rozpoczęcie pracy

<p align="center">
  <img src="docs/screenshots/03-praca-potwierdzenie-startu.png" width="260" alt="Okno potwierdzenia START">
  <img src="docs/screenshots/04-praca-w-trakcie.png" width="260" alt="Ekran PRACA w trakcie zmiany">
</p>

1. Gdy jesteś na miejscu, **wybierz projekt** (kafelek u góry) i stuknij **START**.
2. Aplikacja zapyta *„Rozpocząć pracę?”* z aktualną godziną.
   Stuknij **TAK, ROZPOCZNIJ** (albo **NIE**, jeśli to pomyłka).
3. Karta pokaże **Pracujesz od 07:00**, a pod nią czas w każdym projekcie
   i kolorowy pasek dnia. Przycisk START ma zieloną ramkę i napis **PRACA TRWA**.

Nie musisz trzymać aplikacji otwartej. Czas liczy się dalej, także przy zablokowanym telefonie.

---

## 4. Przerwa i zmiana projektu

<p align="center">
  <img src="docs/screenshots/05-praca-przerwa.png" width="260" alt="Ekran PRACA w czasie przerwy">
</p>

- **Przerwa:** stuknij **PRZERWA**. Karta pokaże **PRZERWA od …**, a żółty licznik
  liczy czas przerwy. Po powrocie stuknij **PRZERWA** jeszcze raz albo **START**
  (*pauza – kliknij aby wznowić*). Przerw może być kilka, sumują się w polu **PRZERWY**.
- **Zmiana projektu w trakcie dnia:** stuknij kafelek innego projektu i potwierdź.
  Od tej chwili czas liczy się do nowego projektu, a w historii pojawi się wpis
  *Zmiana projektu → …*.

---

## 5. Zakończenie pracy

<p align="center">
  <img src="docs/screenshots/06-praca-potwierdzenie-konca.png" width="260" alt="Okno potwierdzenia KONIEC">
</p>

1. Na koniec stuknij **KONIEC** (*zamelduj koniec zmiany*).
2. Aplikacja zapyta *„Zakończyć pracę na dziś?”* i pokaże dzisiejszy czas pracy.
   Stuknij **TAK, ZAKOŃCZ PRACĘ**. Okno zamyka się tylko przyciskiem **NIE**
   albo klawiszem Wstecz, więc nie zamkniesz go przypadkiem.

Jeśli wrócisz do pracy tego samego dnia, możesz znowu stuknąć **START** – dzień będzie
miał kilka bloków pracy (widać je w [historii](#7-historia-kalendarz)).

---

## 6. Brak internetu

<p align="center">
  <img src="docs/screenshots/07-praca-offline.png" width="260" alt="Praca bez internetu">
</p>

**Bez internetu możesz normalnie klikać START, PRZERWA i KONIEC.** Aplikacja zapisze
prawdziwą godzinę kliknięcia w telefonie i wyśle ją sama, gdy wróci zasięg
(komunikat *„Brak internetu – zapisano w telefonie, wyślę później”*).

| Lampka | Znaczenie |
|---|---|
| 🟢 **ONLINE** | jest połączenie, wszystko wysłane |
| 🟠 **WYSYŁAM (n)** | n kliknięć właśnie się wysyła |
| 🔴 **OFFLINE (n)** | brak internetu, n kliknięć czeka w telefonie |
| **SPRAWDŹ** | coś wymaga uwagi (np. ponowne logowanie albo zegar telefonu) |

Jeśli kliknięcia dotrą dopiero następnego dnia, serwer zamieni je we wniosek o korektę,
który zatwierdza szef.

---

## 7. HISTORIA: kalendarz

<p align="center">
  <img src="docs/screenshots/08-historia-kalendarz.png" width="260" alt="Kalendarz miesiąca">
  <img src="docs/screenshots/09-historia-dzien.png" width="260" alt="Szczegóły dnia">
</p>

Zakładka **HISTORIA** pokazuje kalendarz miesiąca (pon–nd). Strzałkami **‹ ›** zmieniasz
miesiąc. W każdym dniu widać przepracowany czas (np. *7:45* = 7 h 45 min).

| Kolor dnia | Znaczenie |
|---|---|
| 🟢 **Zielony** | dzień zakończony poprawnie |
| 🔵 **Niebieski** | zmiana trwa (dzisiaj) |
| 🔴 **Czerwony z ⚠** | czegoś brakuje (np. nie było KONIEC) – zgłoś korektę |
| 🟠 **Pomarańczowa kropka** | do dnia jest wniosek o korektę czekający na szefa |
| ⬜ **Szary** | brak wpisów (weekend, wolne) |

Pod kalendarzem jest **podsumowanie miesiąca**: przepracowane godziny, dni pracy,
dni do poprawy i **czas w każdym projekcie**.

**Stuknij dzień**, aby zobaczyć szczegóły: czas pracy i przerw, podział na projekty,
wszystkie kliknięcia z godzinami oraz przycisk **ZGŁOŚ KOREKTĘ**.
Miesiące zamknięte przez szefa mają kłódkę 🔒 i nie da się ich już poprawiać.

---

## 8. KOREKTY: gdy godziny się nie zgadzają

<p align="center">
  <img src="docs/screenshots/10-korekty-lista.png" width="260" alt="Lista wniosków o korektę">
  <img src="docs/screenshots/11-korekty-wybor-dnia.png" width="260" alt="Wybór dnia korekty">
  <img src="docs/screenshots/12-korekty-formularz.png" width="260" alt="Powód i podgląd zmiany">
</p>

Zapomniałeś kliknąć, kliknąłeś przez pomyłkę albo padł Ci telefon? Nie dzwoń do biura –
złóż **wniosek o korektę**. Szef go zatwierdzi albo odrzuci.

1. Wejdź w **KOREKTY** i stuknij **ZGŁOŚ KOREKTĘ** (albo skrót na ekranie PRACA,
   albo przycisk w szczegółach dnia w HISTORII).
2. **Wybierz dzień.** Na górze są dni **Do poprawy**, niżej pozostałe dni.
3. Wskaż, **co się nie zgadza**, i ustaw godzinę lub projekt dużymi przyciskami –
   nic nie wpisujesz z klawiatury.
4. Wybierz **powód** (np. *Zapomniałem kliknąć*, *Rozładowany telefon*,
   *Brak internetu*, *Pomyłka przy klikaniu*, *Inny*), sprawdź podgląd
   **Przed / Po zmianie** i stuknij **WYŚLIJ DO SZEFA**.

| Status | Znaczenie |
|---|---|
| 🟠 **Czeka na szefa** | wniosek wysłany, brak decyzji |
| 🟢 **Zatwierdzony** | godziny zostały poprawione |
| 🔴 **Odrzucony** | powód jest w polu *Uwaga szefa* |

Przycisk ⟳ odświeża listę. Na jeden dzień może czekać tylko jeden wniosek.

---

## 9. Aktualizacje aplikacji

<p align="center">
  <img src="docs/screenshots/13-aktualizacja-wymuszona.png" width="260" alt="Wymagana aktualizacja">
  <img src="docs/screenshots/14-aktualizacja-opcjonalna.png" width="260" alt="Dostępna aktualizacja">
</p>

Aplikacja sama sprawdza, czy jest nowa wersja (przy uruchomieniu i po powrocie do niej).

- **Wymagana aktualizacja** (zrzut 1) blokuje aplikację, dopóki jej nie zainstalujesz.
  Stuknij **POBIERZ I ZAINSTALUJ**, a potem **Zainstaluj** w oknie Androida.
  Przy pierwszej aktualizacji Android może poprosić o zgodę na instalowanie aplikacji –
  zezwól i wróć.
- **Dostępna aktualizacja** (zrzut 2) to tylko baner – możesz zaktualizować teraz
  (**AKTUALIZUJ**) albo później (✕).

Twoje kliknięcia i logowanie zostają po aktualizacji.

---

## 10. Tryb ciemny, widżet, przypomnienia

<p align="center">
  <img src="docs/screenshots/15-praca-tryb-ciemny.png" width="260" alt="Tryb ciemny">
  <img src="docs/screenshots/16-widget-duzy.png" width="360" alt="Widżet na ekranie głównym">
</p>

- **Tryb ciemny:** przycisk 🌙 obok logo (☀ wraca do jasnego).
- **Widżet na ekranie głównym:** przytrzymaj palec na pustym miejscu ekranu głównego →
  **Widżety** → **Czas pracy**. Są trzy rozmiary (2×2, 4×2, 4×3). Przyciski START,
  PRZERWA i KONIEC działają tak samo jak w aplikacji.
- **Przypomnienia:** po ok. 8 godzinach pracy aplikacja przypomni o KONIEC,
  a po dłuższej przerwie – o powrocie do pracy. Z powiadomienia przejdziesz od razu
  do zakończenia zmiany.
- **Ustawienia i wylogowanie:** przytrzymaj palec na logo w lewym górnym rogu.

---

## 11. Najczęstsze pytania

- **Kliknąłem START przez pomyłkę.** Zgłoś korektę z powodem *Pomyłka przy klikaniu*.
- **Zapomniałem kliknąć KONIEC.** Dzień będzie czerwony w HISTORII. Zgłoś korektę
  i ustaw godzinę zakończenia.
- **Wybrałem zły projekt.** W trakcie dnia po prostu przełącz projekt. Jeśli dzień
  już minął – zgłoś korektę (zmiana projektu).
- **Telefon się rozładował.** Zgłoś korektę z powodem *Rozładowany telefon*.
- **Zmieniłem telefon.** Zainstaluj aplikację na nowym telefonie i zaloguj się.
  Historia jest na serwerze.
- **Nie pamiętam hasła.** Hasło resetuje szef w panelu.
- **„Aplikacja nie została zainstalowana”.** Zobacz uwagę w [punkcie 1](#1-instalacja-i-pierwsze-logowanie).

---

<details>
<summary><b>Dla administratora: jak działają wydania</b></summary>

- Kod aplikacji: prywatne repo `Blink-Laser/Aplikacja-Android-RCP` (połączone z Google AI Studio).
- [`release.yml`](.github/workflows/release.yml) co 15 min sprawdza nowy commit na `main`,
  buduje podpisane APK (wersja `1.2.N`, `versionCode = 100 + N`) i publikuje Release
  z `fijalo-czas-pracy.apk` i `version.json` (`mandatory: true`). Commity zmieniające tylko
  dokumentację (`*.md`, `docs/`) są pomijane. Ręcznie: *Actions → Build & publish → Run workflow*
  (`force` buduje nawet bez nowego commita – **wyśle wymuszoną aktualizację wszystkim**).
- [`screenshots.yml`](.github/workflows/screenshots.yml) po każdym wydaniu renderuje ekrany
  z danymi DEMO (Roborazzi) do [`docs/screenshots/`](docs/screenshots/).
- Sekrety Actions (`KEYSTORE_BASE64`, `STORE_PASSWORD`, `KEY_PASSWORD`, `KEY_ALIAS`,
  `SOURCE_REPO_TOKEN`) synchronizuje Infisical – zmieniaj je tylko tam.
- Telefony sprawdzają `https://ksrv02-40012.wykr.es/czas-pracy/update/version.json`
  (lustro najnowszego wydania na serwerze firmy, z możliwością wstrzymania),
  a w razie awarii serwera `releases/latest/download/version.json` z tego repo.

</details>
