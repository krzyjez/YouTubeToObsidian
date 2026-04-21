# YouTube → transkrypcja → Obsidian Wiki

## 1. Cel

Chodzi o zbudowanie wygodnego i dość odpornego pipeline’u, który pozwala zamieniać wartościowe filmy z YouTube w trwałe, uporządkowane notatki w Obsidianie. Notatki mają nadawać się nie tylko do późniejszego czytania, ale też do dalszej pracy agentów AI w stylu „LLM Wiki”.

Najważniejsze założenia:

1. źródłem mają być filmy z YouTube,
2. wynik ma trafiać do Obsidiana jako Markdown,
3. ważniejsza jest jakość niż minimalny koszt,
4. system ma być wygodny także z Androida i niezależny od jednej przeglądarki,
5. notatki mają być dobrym materiałem wejściowym do dalszego budowania bazy wiedzy.

---

## 2. Dwa możliwe wejścia do systemu

### Wariant A — Obsidian Web Clipper

To oficjalne rozszerzenie Obsidiana do przeglądarki. Pozwala zapisać stronę lub film do vaulta jako notatkę Markdown, korzystając z template’ów.

Dla YouTube daje głównie:

1. tytuł filmu,
2. link,
3. kanał,
4. miniaturę,
5. ewentualnie opis filmu,
6. własne pola z template’u.

To jest wygodne, ale dla filmów ma ograniczenie: samo clipowanie nie daje jeszcze porządnej wiedzy z treści filmu. Trzeba dopiero dołożyć transkrypcję i analizę.

### Wariant B — dedykowana playlista YouTube

Lepszy wariant dla filmów. Użytkownik dodaje ciekawy materiał do własnej playlisty, np.:

1. `For Transcript`
2. `Transcript Done`
3. opcjonalnie `Transcript Error`

Program po stronie użytkownika odczytuje playlistę przez YouTube API, bierze nowe filmy z `For Transcript`, przetwarza je, a potem przenosi do `Done`.

To ma kilka zalet:

1. działa z każdej przeglądarki,
2. działa też na Androidzie,
3. nie zależy od Web Clippera,
4. jest naturalne i szybkie w użyciu,
5. YouTube staje się kolejką wejściową.

Wniosek: dla YouTube lepsza jest **playlista jako wejście**, a Web Clipper może zostać dla artykułów, stron i PDF-ów.

---

## 3. Rekomendowany pipeline dla filmów YouTube

### Etap 1 — wykrycie nowych filmów

Program sprawdza playlistę `For Transcript` i pobiera listę filmów, które nie były jeszcze przetwarzane.

### Etap 2 — pobranie audio

Z filmu pobierane jest przede wszystkim audio, a nie pełne wideo. To oszczędza miejsce i czas.

### Etap 3 — transkrypcja

Audio trafia do usługi Speech-to-Text.

### Etap 4 — diarization

Jeśli dostępne, transkrypcja powinna zawierać podział na rozmówców oraz timestampy.

### Etap 5 — segmentacja tematyczna

Transkrypt nie powinien być dzielony sztywno co kilka minut. Trzeba go podzielić na sensowne odcinki tematyczne, czyli takie, które kończą się tam, gdzie naprawdę kończy się jakiś wątek.

### Etap 6 — summary globalne

Na podstawie całości powstaje ogólne streszczenie filmu w kilku akapitach.

### Etap 7 — zapis do Obsidiana

Wynik trafia jako Markdown do odpowiedniego katalogu w vaultcie.

### Etap 8 — aktualizacja playlisty

Po sukcesie film zostaje przeniesiony z `For Transcript` do `Transcript Done`.

---

## 4. Dlaczego OpenAI jako Speech-to-Text

Po rozważeniu różnych opcji sensowny wybór na start to OpenAI.

Powody:

1. konto już istnieje,
2. nie trzeba zakładać nowego serwisu,
3. można później spiąć transkrypcję i dalszą analizę w jednym ekosystemie,
4. koszt przy kilkunastu–dwudziestu filmach miesięcznie nie powinien być wysoki,
5. jakość wygląda sensownie.

### Orientacyjne koszty

Dla modelu `gpt-4o-transcribe`:

1. około **0,36 USD za godzinę**,
2. około **0,54 USD za 1,5 godziny**.

Dla modelu `gpt-4o-mini-transcribe` byłoby taniej, ale jeśli priorytetem jest jakość, lepszym wyborem jest pełny model.

### Rozmiar pliku audio

Dla 90 minut audio:

1. przy 32 kbps około 21,6 MB,
2. przy 48 kbps około 32,4 MB,
3. przy 64 kbps około 43,2 MB.

To ważne, bo OpenAI ma limit rozmiaru jednego pliku audio. W praktyce dłuższe nagrania trzeba czasem mocniej skompresować lub pociąć na części.

### Diarization

Dużym plusem jest możliwość użycia wariantu z rozdzieleniem rozmówców. To bardzo pomaga przy późniejszej analizie i czytaniu transkrypcji.

---

## 5. Offline kontra online

### Rozwiązanie online

Rekomendacja: OpenAI Speech-to-Text.

Zalety:

1. prostota,
2. dobra jakość,
3. brak konieczności utrzymywania własnego stosu narzędzi,
4. możliwe rozdzielenie mówców,
5. łatwe spięcie z dalszym streszczaniem.

Wady:

1. koszt per minuta,
2. dane wychodzą do usługi zewnętrznej,
3. trzeba pilnować limitów rozmiaru plików.

### Rozwiązanie offline

Typowy zestaw:

1. `faster-whisper` lub Whisper,
2. `WhisperX` do lepszej pracy z timestampami,
3. `pyannote.audio` do diarization.

Zalety:

1. pełna lokalność danych,
2. brak opłat za minutę,
3. duża kontrola nad pipeline’em.

Wady:

1. większa złożoność,
2. trudniejsza konfiguracja,
3. diarization wymaga dodatkowych narzędzi,
4. sensownie działa głównie z dobrym GPU,
5. jakość może być trochę słabsza od nowoczesnych usług chmurowych.

Wniosek: jeśli celem jest wygoda i jakość, **OpenAI wygląda lepiej jako domyślny wybór**, a offline można traktować jako plan B.

---

## 6. Jak streszczać transkrypt sensownie

Nie należy robić wszystkiego jednym promptem typu „podsumuj ten długi transkrypt”. To daje niestabilne wyniki.

Lepiej rozdzielić to na etapy:

1. transkrypcja,
2. segmentacja tematyczna,
3. summary globalne,
4. opis segmentów.

### Poziom 1 — Summary globalne

To ma być ogólne streszczenie filmu w 5–7 akapitach, zawierające:

1. główną tezę,
2. najważniejsze wątki,
3. najciekawsze argumenty,
4. to, czym film różni się od innych podobnych materiałów,
5. najważniejsze praktyczne wnioski.

### Poziom 2 — Description / Timeline

To ma być lista sensownych segmentów z timestampami, np.:

* `00:00–04:30` — wprowadzenie i postawienie problemu,
* `04:31–11:20` — pierwszy główny argument,
* `11:21–18:10` — kontrargument i przykład praktyczny.

To nie powinien być podział mechaniczny. Granice mają wynikać z treści, a nie z zegarka.

---

## 7. Jak segmentować film

Najlepszy pomysł to oddzielny etap segmentacji tematycznej.

Model powinien szukać takich sygnałów jak:

1. zmiana głównego pytania,
2. przejście do nowego argumentu,
3. przejście z teorii do przykładu,
4. wyraźna zmiana perspektywy rozmówców,
5. zamknięcie jednego wątku i otwarcie kolejnego.

Dobrą praktyką jest wymuszenie na modelu strukturalnego wyjścia w JSON, np.:

```json
{
  "segments": [
    {
      "start": "00:00:00",
      "end": "00:04:32",
      "title": "Postawienie głównej tezy",
      "summary": "Rozmówcy wprowadzają temat i określają, dlaczego jest ważny.",
      "main_speakers": ["Speaker 1", "Speaker 2"],
      "boundary_reason": "Po tym fragmencie rozmowa przechodzi do pierwszego konkretnego argumentu."
    }
  ]
}
```

Pole `boundary_reason` jest szczególnie cenne, bo zmusza model do uzasadnienia, dlaczego akurat tu kończy segment.

---

## 8. Jak to się ma do Karpathy / LLM Wiki

Pomysł Karpathy’ego nie polega tylko na tym, żeby trzymać notatki w Obsidianie. Sedno jest takie, żeby agent budował i utrzymywał **trwałą bazę wiedzy**, a nie za każdym razem zaczynał od zera.

W tym ujęciu:

1. Obsidian jest miejscem, gdzie wiedza jest przechowywana i oglądana,
2. agent jest „wykonawcą”, który tę wiedzę czyta, aktualizuje i porządkuje,
3. Markdownowe notatki są trwałym artefaktem, który z czasem rośnie.

### Co z tego wynika dla naszego projektu

To, co tutaj projektujemy, nie konkuruje z pomysłem Karpathy’ego. To jest raczej **warstwa wejściowa** dla takiego systemu.

Innymi słowy:

1. nasz pipeline przygotowuje porządne notatki z filmów,
2. później agent może z tych notatek budować strony tematyczne, porównania, syntezy i wiki-linki.

Czyli:

* **nasz projekt** = dobry „ingestion pipeline” dla YouTube,
* **LLM Wiki** = sposób, w jaki agent później robi z tego rosnącą bazę wiedzy.

---

## 9. Czym są projekty typu `obsidian-wiki` i `llm-wiki`

### `obsidian-wiki`

To raczej nie jest wielka aplikacja działająca w tle. Bardziej przypomina:

1. zestaw reguł,
2. strukturę katalogów,
3. prompty i skille,
4. workflow dla agenta,
5. sposób organizowania pracy na vaultcie Obsidiana.

Czyli to bardziej **rusztowanie organizacyjne** niż osobny ciężki program.

### `llm-wiki`

To bardziej rozbudowane podejście. Zamiast tylko opisywać zasady, projekt zmierza do tworzenia konkretnych artefaktów i eksportów, które mogą być używane przez inne narzędzia i agentów.

Można to rozumieć jako krok dalej:

1. nie tylko reguły,
2. ale też konkretny pipeline generujący wiedzę i eksporty.

---

## 10. Docelowa architektura

Najbardziej sensowny obraz całości wygląda tak:

### Wejścia

1. artykuły / strony / PDF-y → Web Clipper lub inne źródła,
2. filmy YouTube → playlista `For Transcript`.

### Obróbka źródeł

1. YouTube → audio → transkrypcja → diarization → segmentacja → summary,
2. artykuły → ekstrakcja treści → summary → notatka,
3. PDF-y → ekstrakcja → notatki → źródła.

### Wynik

Wszystko trafia do Obsidiana jako uporządkowane notatki Markdown.

### Warstwa wiedzy

Nad tym agent może budować:

1. strony tematyczne,
2. porównania źródeł,
3. syntezy,
4. indeksy,
5. linki wiki,
6. aktualizacje istniejących stron.

---

## 11. Rekomendacja końcowa

Na ten moment najbardziej sensowny kierunek wygląda tak:

1. dla YouTube używać **playlisty `For Transcript`** jako wejścia,
2. do transkrypcji użyć **OpenAI `gpt-4o-transcribe`** lub wariantu z diarization,
3. wyniki zapisywać do Obsidiana jako Markdown,
4. summary robić dwuetapowo:

   1. segmentacja,
   2. summary globalne,
5. traktować te notatki jako materiał wejściowy do późniejszego systemu w stylu **LLM Wiki**.

To rozwiązanie jest wygodne, dość odporne i dobrze pasuje do tego, jak naprawdę korzysta się z YouTube i Obsidiana.

---

## 12. Najważniejszy wniosek w jednym akapicie

Jeśli celem jest nie tylko „mieć transkrypcję”, ale naprawdę budować własną bazę wiedzy, to najlepszym podejściem wydaje się połączenie trzech rzeczy: wygodnego wejścia z YouTube przez playlistę, dobrej transkrypcji i segmentacji przez OpenAI oraz trwałego zapisu wyników w Obsidianie. Dopiero na tak przygotowanym materiale warto budować bardziej ambitny system agentowy w stylu Karpathy’ego, który aktualizuje i rozwija wiki zamiast za każdym razem od nowa odpowiadać na pytania z surowych źródeł.
