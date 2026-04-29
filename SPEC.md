# YouTube to Obsidian - specyfikacja robocza

## 1. Cel projektu

Celem projektu jest stworzenie lokalnego pipeline'u, który zamienia wartościowe filmy z YouTube w trwałe, uporządkowane notatki Markdown w Obsidianie.

System ma służyć nie tylko do archiwizacji transkryptów, ale także do budowania osobistej bazy wiedzy, która może być później rozwijana przez agentów AI w stylu LLM Wiki.

## 2. Główne założenia

1. Źródłem wejściowym są filmy z YouTube.
2. Wynik ma trafiać do vaulta Obsidiana jako plik Markdown.
3. Priorytetem jest jakość transkrypcji i użyteczność notatki.
4. System powinien być wygodny również z Androida.
5. Pipeline powinien zapisywać czytelne artefakty pośrednie, aby człowiek mógł łatwo sprawdzić wynik pracy.
6. Domyślnym silnikiem transkrypcji ma być ElevenLabs Scribe v2.
7. Transkrypcja odbywa się przez bezpośrednie użycie `source_url` w ElevenLabs Scribe v2.
8. Program nie implementuje lokalnego pobierania audio w MVP.
9. Analiza transkryptu ma być wykonywana przez OpenAI API.
10. Aplikacja ma działać lokalnie jako worker obsługujący playlistę YouTube.
11. Katalog roboczy aplikacji i artefakty pośrednie mają być przechowywane poza vaultem Obsidiana.
12. Vault Obsidiana otrzymuje dopiero finalne pliki: główną notatkę wiedzy oraz osobny pełny transkrypt Markdown.

## 3. Rekomendowany MVP

Docelowa wersja startowa:

1. aplikacja uruchamia się lokalnie,
2. sprawdza dedykowaną playlistę YouTube z filmami do przetworzenia,
3. wykrywa filmy, których jeszcze nie przetwarzała,
4. wysyła URL filmu do ElevenLabs Scribe v2 przez `source_url`,
5. zapisuje czytelną transkrypcję jako Markdown we własnym katalogu roboczym,
6. wykonuje segmentację i streszczenie przez OpenAI API,
7. zapisuje artefakty analizy we własnym katalogu roboczym,
8. dopiero na końcu generuje finalne pliki Markdown w vaultcie Obsidiana: notatkę wiedzy i pełny transkrypt.

Pipeline techniczny:

```text
URL YouTube
  -> Scribe v2 przez source_url
  -> transcript.readable.md
  -> OpenAI API
  -> note.md + transcript.md
  -> Obsidian vault
```

## 4. Model działania aplikacji

Aplikacja ma działać jako lokalny worker w tle. Nie jest to przede wszystkim narzędzie interaktywne, które użytkownik ręcznie uruchamia dla każdego filmu.

Przewidywany tryb pracy:

1. repozytorium aplikacji znajduje się lokalnie na dysku,
2. aplikacja jest uruchamiana przez użytkownika albo zewnętrzny mechanizm Windows,
3. aplikacja cyklicznie sprawdza playlistę YouTube `For Transcript`,
4. dla nowych filmów uruchamia pipeline transkrypcji i analizy,
5. wszystkie dane robocze zapisuje we własnym katalogu aplikacji,
6. finalną notatkę Markdown i pełny transkrypt Markdown zapisuje do wskazanego katalogu vaulta Obsidiana,
7. po sukcesie przenosi film do playlisty `Transcript Done`,
8. usuwa lokalny wpis stanu dla tego filmu.

Konsekwencje architektoniczne:

1. potrzebny jest stabilny lokalny stan przetwarzania,
2. pipeline musi być odporny na restart komputera,
3. każdy etap powinien być idempotentny albo umieć wznowić pracę,
4. Obsidian vault nie powinien zawierać plików tymczasowych,
5. logi i błędy powinny trafiać do katalogu aplikacji, nie do vaulta.

## 5. Technologia

Projekt ma być napisany w C# jako lokalna aplikacja .NET uruchamiana z linii komend.

Uzasadnienie:

1. użytkownik zna C# i środowisko .NET,
2. aplikacja działa lokalnie na Windowsie,
3. istnieje już biblioteka do EmailLabs, której program ma używać do powiadomień email,
4. .NET dobrze obsługuje konfigurację, logowanie, HTTP, dependency injection i lokalne workery.

Podstawowy stos:

1. język: C#,
2. platforma: aktualny .NET LTS albo aktualna stabilna wersja .NET używana lokalnie,
3. typ aplikacji: konsolowa aplikacja CLI / worker,
4. hosting: `Microsoft.Extensions.Hosting`,
5. konfiguracja: `Microsoft.Extensions.Configuration`,
6. logowanie: `Microsoft.Extensions.Logging`,
7. HTTP/API: `HttpClient` / `IHttpClientFactory`,
8. powiadomienia email: istniejąca biblioteka do EmailLabs,
9. lokalny stan: `app-data/state.json`,
10. artefakty robocze: pliki Markdown i JSON w katalogu `app-data`.

Docelowa komenda:

```powershell
ytobsidian run
```

Tryb diagnostyczny pojedynczego filmu:

```powershell
ytobsidian run "https://www.youtube.com/watch?v=..."
```

Proponowany podział odpowiedzialności:

1. `YouTubePlaylistService` - odczyt playlisty `For Transcript` i przenoszenie filmów do `Transcript Done`,
2. `ElevenLabsTranscriptionService` - transkrypcja przez Scribe v2 i `source_url`,
3. `TranscriptRenderer` - zamiana odpowiedzi transkrypcji na `transcript.readable.md`,
4. `OpenAiAnalysisService` - segmentacja i streszczenie przez OpenAI API,
5. `ObsidianNoteWriter` - zapis finalnej notatki Markdown i pełnego transkryptu Markdown do vaulta,
6. `EmailNotificationService` - wysyłka powiadomień o błędach przez EmailLabs,
7. `StateStore` - odczyt i zapis `app-data/state.json`.

## 6. Źródło filmów

Podstawowym źródłem filmów jest dedykowana playlista YouTube `For Transcript`.

Program sprawdza playlistę, pobiera filmy znajdujące się w kolejce i przetwarza te, które mają wpis w lokalnym `state.json` albo zostały właśnie wykryte na playliście.

Po poprawnym zakończeniu pracy program przenosi film do playlisty `Transcript Done`.

Program obsługuje też tryb diagnostyczny dla pojedynczego URL-a. Jeśli przy uruchomieniu zostanie przekazany link do filmu, aplikacja przetwarza ten jeden film zamiast sprawdzać playlistę.

Przykład:

```powershell
ytobsidian run "https://www.youtube.com/watch?v=..."
```

Ten tryb jest etapem implementacyjnym i narzędziem testowym. Normalny tryb pracy aplikacji opiera się na playliście.

## 7. Dostarczenie materiału do transkrypcji

Program przekazuje do ElevenLabs URL filmu YouTube przez parametr `source_url`.

ElevenLabs Speech to Text API obsługuje `source_url` dla URL-i YouTube.

Jeżeli transkrypcja przez `source_url` zakończy się błędem, program nie próbuje alternatywnego pobierania audio. Błąd jest logowany, a użytkownik dostaje powiadomienie email.

## 8. Transkrypcja - ElevenLabs Scribe v2

Domyślnym silnikiem transkrypcji powinien być ElevenLabs Scribe v2.

Uzasadnienie:

1. bardzo dobra jakość transkrypcji,
2. obsługa ponad 90 języków,
3. word-level timestamps,
4. diarization do 32 mówców,
5. keyterm prompting,
6. dynamiczne tagowanie zdarzeń audio,
7. korzystne limity plików względem wielu alternatyw.

Parametry transkrypcji:

Używamy najnowszego i najlepszego modelu ElevenLabs dla transkrypcji, czyli `scribe_v2`, oraz wejścia `source_url` z URL-em filmu YouTube.

Większość parametrów API zostaje na wartościach domyślnych ElevenLabs. Nie konfigurujemy parametrów tylko dlatego, że istnieją.

Parametry wysyłane do ElevenLabs:

```text
model_id: scribe_v2
source_url: <youtube_url>
diarize: true
tag_audio_events: true
```

Decyzje dla pozostałych parametrów:

1. `language_code`
   Zostawić domyślne automatyczne wykrywanie języka.

   Uzasadnienie: playlista może zawierać filmy po polsku i angielsku. Jawne ustawienie języka ma sens dopiero, jeśli pojawi się problem jakościowy albo osobne profile per playlista/kanał.

2. `num_speakers`
   Zostawić domyślnie.

   Uzasadnienie: nie znamy liczby rozmówców z góry. Wymuszanie liczby mówców mogłoby psuć filmy, które nie pasują do założenia.

3. `timestamps_granularity`
   Zostawić domyślnie.

   Uzasadnienie: domyślne word-level timestampy są użyteczne do segmentacji i późniejszego linkowania do fragmentów filmu.

4. `tag_audio_events`
   Ustawić `true`.

   Uzasadnienie: znaczniki typu śmiech, muzyka albo oklaski mogą zmieniać interpretację wypowiedzi. Jeśli ktoś mówi coś żartem, sam tekst może tego nie pokazać, a informacja o śmiechu pomaga zachować właściwy kontekst.

5. `webhook`
   Zostawić domyślnie, czyli bez webhooka.

   Uzasadnienie: lokalny worker na Windows nie ma naturalnego publicznego endpointu do odbioru webhooków. Synchroniczne wywołanie jest prostsze i lepiej pasuje do pierwszej wersji.

Odpowiedź ElevenLabs jest po odebraniu zamieniana na czytelny transkrypt Markdown.

### Ograniczenia `source_url`

Program używa `source_url` z publicznym URL-em YouTube.

Dokumentacja nie podaje w tym miejscu osobnego, precyzyjnego limitu długości ani rozmiaru tylko dla YouTube przez `source_url`. Dlatego nie zakładamy z góry, że trzeba dzielić materiał na części.

Program nie dzieli audio na części.

Jeśli `source_url` zwróci błąd, program zapisuje błąd w logu i wysyła powiadomienie email.


## 9. Analiza transkryptu

Po transkrypcji potrzebne są dwa główne etapy:

1. segmentacja tematyczna,
2. globalne streszczenie filmu.

Segmentacja nie powinna być mechanicznym dzieleniem co kilka minut. Granice segmentów powinny wynikać ze zmiany tematu, argumentu, przykładu lub perspektywy rozmówców.

Program wywołuje OpenAI API i generuje `analysis.md` na podstawie czytelnego transkryptu.

Model OpenAI używany do analizy jest ustawieniem konfiguracyjnym. Zmiana modelu nie zmienia struktury programu ani formatu artefaktów.

## 10. Struktura plików w Obsidianie

Każdy film tworzy w vaultcie Obsidiana dwa pliki:

```text
Sources/YouTube/Notes/{title}.md
Sources/YouTube/Transcripts/{title}.transcript.md
```

Główna notatka jest przeznaczona do codziennego czytania i pracy z wiedzą. Pełny transkrypt jest osobnym plikiem źródłowym, do którego może sięgnąć człowiek albo agent AI, gdy potrzebna jest pełna treść rozmowy.

### Główna notatka

Proponowany układ pliku `Sources/YouTube/Notes/{title}.md`:

```markdown
---
type: youtube_note
source: youtube
url: "https://www.youtube.com/watch?v=..."
video_id: "..."
channel: "..."
title: "..."
published: "YYYY-MM-DD"
processed: "YYYY-MM-DD"
transcription_engine: "elevenlabs_scribe_v2"
analysis_engine: "openai_api"
source_language: "en"
note_language: "pl"
status: done
transcript: "../Transcripts/Tytul filmu.transcript.md"
tags:
  - temat-do-uzupelnienia
  - obszar-wiedzy
---

# Tytuł filmu

## Link

https://www.youtube.com/watch?v=...

## Source Transcript

[[../Transcripts/Tytul filmu.transcript]]

## Global Summary

Kilka akapitów streszczenia.

## Key Takeaways

- Najważniejszy wnioseki lub tezy
- Linki do narzędzi lub technologii opisywanych w programie
- Linki do osób, źródeł lub innych elementów poruszonych w filmie

## Timeline

- [00:00:00](https://www.youtube.com/watch?v=VIDEO_ID&t=0s) - Postawienie tezy. Krótkie streszczenie tego, co dzieje się w segmencie.
- [00:04:33](https://www.youtube.com/watch?v=VIDEO_ID&t=273s) - Pierwszy główny argument. Krótkie streszczenie argumentu i przykładów.
- [00:12:11](https://www.youtube.com/watch?v=VIDEO_ID&t=731s) - Kontrargument albo zmiana perspektywy. Krótkie streszczenie dalszego wątku.

## Segments

### [00:00:00](https://www.youtube.com/watch?v=VIDEO_ID&t=0s) - Postawienie tezy

Opis segmentu.

Boundary reason: dlaczego tutaj kończy się segment.
```

### Pełny transkrypt

Proponowany układ pliku `Sources/YouTube/Transcripts/{title}.transcript.md`:

```markdown
---
type: youtube_transcript
source: youtube
url: "https://www.youtube.com/watch?v=..."
video_id: "..."
channel: "..."
title: "..."
published: "YYYY-MM-DD"
processed: "YYYY-MM-DD"
transcription_engine: "elevenlabs_scribe_v2"
source_language: "en"
note: "../Notes/Tytul filmu.md"
---

# Tytuł filmu - transkrypt

Główna notatka: [[../Notes/Tytul filmu]]

## Transcript

### [00:00:00](https://www.youtube.com/watch?v=VIDEO_ID&t=0s)

Speaker 1: ...

### [00:00:34](https://www.youtube.com/watch?v=VIDEO_ID&t=34s)

Speaker 2: ...
```

Tagi nie powinny opisywać źródła typu `youtube` albo `transcript`, bo te informacje są już w polach `type` i `source`. Tagi mają służyć do tematycznej organizacji wiedzy w Obsidianie, np. `ai`, `programowanie`, `ekonomia`, `psychologia`, `produktywnosc`, `historia`, `zdrowie`.

Notatka główna jest po polsku. Pełny transkrypt pozostaje w języku oryginału filmu.

## 11. Artefakty pośrednie

Artefakty pośrednie powinny być zapisywane poza vaultem Obsidiana, we własnym katalogu roboczym aplikacji. Vault ma zawierać tylko finalne notatki Markdown.

Przykładowa struktura katalogu:

```text
app-data/
  videos/
    VIDEO_ID/
      metadata.json
      transcript.readable.md
      analysis.md
  logs/
    app.log
  state.json
```

Opis plików:

1. `app-data/state.json`
   Globalny stan workera. Przechowuje wyłącznie stan filmów, które nadal znajdują się na playliście `For Transcript` i są w trakcie obsługi albo czekają na obsługę.

   Zasada:

   Dopóki film jest na playliście `For Transcript`, aplikacja musi mieć opis jego stanu. Po zakończeniu pracy film zostaje przeniesiony do playlisty `Transcript Done`, a lokalny wpis w `state.json` jest usuwany.

   `state.json` nie jest archiwum przetworzonych filmów i nie powinien przechowywać historii zakończonych materiałów.

   Struktura `state.json`:

   ```json
   {
     "jobs": {
       "VIDEO_ID": {
         "status": "transcribing",
         "playlist_item_id": "..."
       }
     }
   }
   ```

   Opis pól:

   1. `jobs`
      Obiekt z aktywnymi zadaniami. Kluczem jest `video_id` z YouTube. Wartością jest stan przetwarzania tego filmu.

   2. `VIDEO_ID`
      Identyfikator filmu YouTube, np. `dQw4w9WgXcQ`. Używamy go jako stabilnego klucza zadania, nazwy katalogu roboczego i sposobu powiązania plików z konkretnym filmem.

   3. `status`
      Aktualny etap pracy nad filmem.

      Dozwolone wartości:

      ```text
      discovered      - film znaleziony na playliście
      transcribing    - trwa transkrypcja w ElevenLabs
      transcribed     - zapisano transcript.readable.md
      analyzing       - trwa segmentacja i summary przez OpenAI API
      analyzed        - zapisano analysis.md
      rendering_note  - trwa generowanie finalnych plików Markdown w vaultcie
      moving_to_done  - trwa przenoszenie filmu do playlisty Transcript Done
      error           - przetwarzanie zakończone błędem
      ```

      To pole jest potrzebne, żeby worker po restarcie wiedział, od którego etapu wznowić pracę.

   4. `playlist_item_id`
      Identyfikator elementu playlisty `For Transcript`, nie to samo co `video_id`.

      To pole jest potrzebne do usunięcia konkretnego wpisu z playlisty `For Transcript` po dodaniu filmu do `Transcript Done`. YouTube Data API usuwa element playlisty po `playlist_item_id`, a nie po samym `video_id`.

   Katalog roboczy filmu wynika z konwencji:

   ```text
   app-data/videos/{VIDEO_ID}
   ```

2. `app-data/logs/app.log`
   Główny log aplikacji. Zawiera start i koniec cyklu pracy, znalezione filmy, błędy API, informacje o zapisanych plikach i decyzje workera.

3. `app-data/videos/VIDEO_ID/metadata.json`
   Metadane filmu pobrane z YouTube albo zapisane z playlisty: `video_id`, URL, tytuł, kanał, data publikacji, czas dodania do playlisty, `playlist_item_id`, status prywatności jeśli jest dostępny.

4. `app-data/videos/VIDEO_ID/transcript.readable.md`
   Pełna transkrypcja w czytelnym Markdownie. Zawiera tekst wypowiedzi, timestampy, mówców i istotne znaczniki zdarzeń audio.

5. `app-data/videos/VIDEO_ID/analysis.md`
   Czytelny wynik analizy przez OpenAI API: globalne streszczenie, lista segmentów z timestampami, krótkie opisy, tagi tematyczne i najważniejsze wnioski. Ten plik jest artefaktem roboczym dla człowieka i może być bezpośrednio użyty przy składaniu finalnej notatki.

Finalne pliki w vaultcie są generowane z `metadata.json`, `transcript.readable.md` i `analysis.md`.


## 12. Przenoszenie filmów między playlistami

W wariancie playlistowym program po sukcesie przenosi film z `For Transcript` do `Transcript Done`.

Techniczny przebieg:

1. dodanie filmu do playlisty `Transcript Done`,
2. usunięcie konkretnego `playlistItem` z playlisty `For Transcript`.

Po poprawnym przeniesieniu filmu do `Transcript Done` program usuwa lokalny wpis z `state.json`.

## 13. Obsługa błędów

Program nie używa playlisty błędów.

Jeśli przetwarzanie filmu zakończy się błędem:

1. program zapisuje szczegóły błędu w `app-data/logs/app.log`,
2. ustawia status zadania na `error` w `state.json`,
3. wysyła do użytkownika email z informacją o błędzie,
4. zostawia film na playliście `For Transcript`.

Email powinien zawierać:

1. tytuł filmu,
2. URL filmu,
3. etap, na którym wystąpił błąd,
4. treść lub kod błędu,
5. ścieżkę do logu aplikacji.

## 14. Uruchamianie programu

Sposób uruchamiania programu jest konfiguracją środowiska Windows, a nie częścią logiki aplikacji.

Program powinien obsługiwać dwa tryby:

1. normalny tryb playlistowy, uruchamiany bez URL-a,
2. diagnostyczny tryb pojedynczego filmu, uruchamiany z URL-em jako parametrem.

Przykład trybu playlistowego:

```powershell
ytobsidian run
```

Przykład trybu diagnostycznego:

```powershell
ytobsidian run "https://www.youtube.com/watch?v=..."
```

## 15. Proponowane etapy implementacji

### Etap 1 - spike techniczny

Cele:

1. sprawdzić transkrypcję publicznego filmu przez Scribe v2 i `source_url`,
2. sprawdzić stabilność `source_url` na kilku typu filmach (pojedynczy lektor, kilku rozmówców),
3. zapisać `transcript.readable.md`,
4. sprawdzić, czy odpowiedź zawiera oczekiwane timestampy i diarization,
5. ręcznie wygenerować Markdown z transkryptu,
6. sprawdzić OpenAI API na krótkim i średnim transkrypcie.

Wynik:

Potwierdzenie, że `source_url` działa dla publicznych filmów YouTube używanych w projekcie.

### Etap 2 - MVP dla pojedynczego URL-a

Funkcje:

1. tryb pojedynczego URL-a przez parametr komendy `run`,
2. konfiguracja ścieżki vaulta,
3. wywołanie Scribe v2,
4. zapis artefaktów,
5. wygenerowanie Markdown,
6. podstawowe logowanie błędów.

Ten etap jest trybem developerskim, który pozwala przetestować pipeline bez YouTube API i playlisty.

### Etap 3 - worker playlistowy

Funkcje:

1. konfiguracja playlisty wejściowej,
2. odczyt nowych filmów,
3. lokalny stan przetwarzania,
4. przetwarzanie kolejki,
5. zapis finalnej notatki i pełnego transkryptu do vaulta,
6. przeniesienie filmu do `Transcript Done`.

### Etap 4 - powiadomienia email

Funkcje:

1. konfiguracja adresu odbiorcy,
2. wysyłanie wiadomości po błędzie,
3. umieszczenie w wiadomości URL-a filmu, etapu i treści błędu.

### Etap 5 - poprawki jakościowe

Funkcje:

1. lepsze szablony Markdown,
2. generowanie tagów,
3. wiki-linki,
4. indeksy tematyczne,
5. integracja z późniejszym LLM Wiki.

## 16. Podobne projekty i inspiracje

Te projekty pokazują, jak inni rozwiązują podobny problem. Większość z nich opiera się na napisach YouTube, Whisperze, pluginach Obsidiana albo automatyzacjach low-code. Nasz projekt różni się tym, że jest lokalnym workerem C# i zaczyna od wysokiej jakości transkrypcji przez ElevenLabs Scribe v2.

### steipete/summarize

Link: https://github.com/steipete/summarize

Co to jest:

CLI i rozszerzenie przeglądarkowe do streszczania URL-i, plików, YouTube, audio/wideo, PDF-ów i podcastów. Projekt ma też lokalny daemon, media-aware flow, obsługę slajdów z wideo, OCR, cache, metryki i różne tryby outputu.

Technologia:

TypeScript/Node, pnpm, CLI, Chrome/Firefox extension, lokalny daemon. Dla funkcji medialnych używa narzędzi takich jak `yt-dlp`, `ffmpeg`, OCR i różni providerzy transkrypcji.

Co możemy zapożyczyć:

- wyraźny podział między CLI, workerem i przetwarzaniem właściwym,
- statusy i metryki wykonania,
- podejście: najpierw ekstrakcja treści, potem analiza,
- tryby outputu typu Markdown, diagnostyka i metryki,
- lokalny daemon jako przykład programu współpracującego z narzędziem użytkownika.

Czy włączamy technologię do naszego workflow:

Nie. To duży stack TypeScript/Node i idzie w szerszym kierunku niż nasza aplikacja. Traktujemy go jako inspirację architektoniczną.

### ardakalayci/ytsummarizer

Link: https://github.com/ardakalayci/ytsummarizer

Co to jest:

Plugin Obsidiana, który pobiera transkrypt YouTube i generuje streszczenie przez OpenAI. Pozwala przeglądać transkrypt w sidebarze albo tworzyć notatki z transkryptem i summary. Obsługuje timestampy linkujące do filmu, wybór modelu i custom prompt.

Technologia:

TypeScript, Obsidian plugin, OpenAI SDK.

Co możemy zapożyczyć:

- interaktywne timestampy prowadzące do konkretnego momentu filmu,
- możliwość customizacji promptu,
- rozdzielenie transkryptu i wygenerowanej notatki,
- konfigurację języka transkryptu.

Czy włączamy technologię do naszego workflow:

Nie. To plugin Obsidiana, a nasz program ma być lokalnym workerem C# zapisującym finalny plik Markdown do vaulta.

### ozdemir08/youtube-video-summarizer

Link: https://github.com/ozdemir08/youtube-video-summarizer

Co to jest:

Plugin Obsidiana, który pobiera informacje i transkrypt filmu YouTube, dzieli transkrypt na fragmenty i używa OpenAI do wyciągnięcia najważniejszych punktów. Jest prostym przykładem ścieżki: transkrypt -> chunking -> summary -> notatka Obsidian.

Technologia:

TypeScript, JavaScript, CSS, Obsidian plugin, `youtube-transcript`, OpenAI SDK.

Co możemy zapożyczyć:

- prosty chunking długich transkryptów przed analizą LLM,
- minimalny format wynikowej notatki,
- pobieranie i przechowywanie metadanych filmu.

Czy włączamy technologię do naszego workflow:

Nie. Projekt jest bardziej inspiracją historyczną niż gotowym komponentem dla naszego C# workera.

### rmccorkl/TubeSage

Link: https://github.com/rmccorkl/tubesage

Co to jest:

Rozbudowany plugin Obsidiana do tworzenia strukturalnych notatek z YouTube. Obsługuje pojedyncze filmy, playlisty, kanały, wielu providerów LLM, timestamp links, szablony przez Templater, mobile support, recovery i monitoring wydajności.

Technologia:

TypeScript, Obsidian plugin, LangChain, OpenAI, Anthropic, Gemini, Ollama, YouTube API.

Co możemy zapożyczyć:

- timestampowane nagłówki i linki do oglądania konkretnego fragmentu filmu,
- batch processing playlist,
- podział odpowiedzialności na transcript extractor, summarizer i timestamp processor,
- template-driven note formatting,
- lepsze komunikaty błędów.

Czy włączamy technologię do naszego workflow:

Nie. Nie chcemy robić pluginu Obsidiana ani przenosić się na TypeScript. To dobry projekt do podpatrzenia struktury modułów i formatu notatek.

**Zainstaluje by zobaczyć jak to działa**

### lifesized/youtube-transcriber

Link: https://github.com/lifesized/youtube-transcriber

Co to jest:

Lokalna aplikacja webowa, Chrome extension, MCP server i skill do transkrypcji YouTube oraz Spotify. Ma kolejkę, persistent library, duplicate detection, eksport Markdown, SQLite, REST API i kilka trybów transkrypcji.

Technologia:

Next.js, TypeScript, React, Prisma, SQLite, Python/Whisper, Chrome extension, MCP server.

Co możemy zapożyczyć:

- kolejkę przetwarzania,
- duplicate detection,
- SQLite jako możliwą przyszłą alternatywę dla `state.json`,
- eksport Markdown z frontmatter,
- lokalny REST API jako kierunek rozbudowy, jeśli kiedyś pojawi się UI.

Czy włączamy technologię do naszego workflow:

Nie. To duży stack webowy. Warto zapożyczyć pomysły, ale nie technologię.

### lstrzepek/obsidian-yt-transcript

Link: https://github.com/lstrzepek/obsidian-yt-transcript

Co to jest:

Plugin Obsidiana do wstawiania transkryptu YouTube bezpośrednio do notatki albo panelu bocznego. Ma prosty mobile-friendly workflow, clickable timestamps i możliwość pracy na zaznaczonym linku, schowku albo ręcznie podanym URL-u.

Technologia:

TypeScript, Obsidian plugin, `node-html-parser`, `protobufjs`.

Co możemy zapożyczyć:

- prosty format transkryptu z timestampami,
- czytelny układ transkryptu wewnątrz Markdown,
- workflow wykrywania URL-a z wejścia użytkownika,
- clickable timestamps jako element finalnej notatki.

Czy włączamy technologię do naszego workflow:

Nie. To plugin Obsidiana, ale jest bardzo dobrym punktem odniesienia dla czytelności transkryptu.

### prateekjain24/TubeScribe

Link: https://github.com/prateekjain24/TubeScribe

Co to jest:

Pythonowy CLI `ytx` do pobierania audio z YouTube, transkrypcji przez różne silniki i eksportu JSON, SRT oraz Markdown. Ma cache, health check, chapter processing, summary i eksport notatek.

Technologia:

Python 3.10+, FFmpeg, yt-dlp, Whisper, whisper.cpp, Gemini, OpenAI, Deepgram. ElevenLabs jest opisane jako stub/pending.

Co możemy zapożyczyć:

- komendę `health check`,
- przemyślany układ cache/artifacts,
- eksport Markdown z frontmatter,
- chapter outline i timestamp policy,
- rozdzielenie providerów transkrypcji od reszty pipeline'u.

Czy włączamy technologię do naszego workflow:

Nie w MVP. My nie pobieramy audio i nie używamy Pythona. Najbardziej przydatny do zapożyczenia jest pomysł `health check`.
@A co to za komenda?

### n8n workflow

Link: https://n8n.io/workflows/3886-send-youtube-video-summaries-to-obsidian-via-dropbox/

Co to jest:

Gotowy workflow automatyzacji: harmonogram -> playlista YouTube -> transcript przez RapidAPI -> OpenAI -> Markdown -> Dropbox/Obsidian -> usunięcie filmu z playlisty.

Technologia:

n8n low-code workflow, YouTube OAuth2, OpenAI, Dropbox, RapidAPI.

Co możemy zapożyczyć:

- playlistę YouTube jako kolejkę wejściową,
- usuwanie/przenoszenie filmu po przetworzeniu,
- harmonogram jako sposób uruchamiania,
- YAML frontmatter i internal links do Obsidiana,
- potwierdzenie, że taki workflow jest realnym, powtarzalnym wzorcem.

Czy włączamy technologię do naszego workflow:

Nie. n8n mógłby zastąpić nasz program, ale nie pasuje do decyzji o lokalnym C# workerze.

### YouTube Transcript to Obsidian skill

Link: https://mcpmarket.com/tools/skills/youtube-transcript-to-obsidian

Powiązane repo: https://github.com/wilbeibi/claude-toolkit

Co to jest:

Agent skill do zamiany transkryptów YouTube w strukturalne notatki Obsidiana. Skupia się na precyzyjnym Markdownie, timestampach, calloutach i zachowaniu technicznych szczegółów zamiast agresywnego streszczania.

Technologia:

Skill dla agenta/Claude Code. Powiązane repo jest głównie w Pythonie, ale wartością projektu są przede wszystkim instrukcje i sposób formatowania Markdown.

Co możemy zapożyczyć:

- styl promptu do transformacji transkryptu w notatkę,
- nacisk na zachowanie szczegółów technicznych,
- callouty Obsidiana dla ostrzeżeń, cytatów, przykładów i ważnych tez,
- timestampowane sekcje zamiast samego streszczenia.

Czy włączamy technologię do naszego workflow:

Nie jako zależność. Możemy zapożyczyć styl promptu i formatowania finalnego Markdown.

### Wnioski dla naszego projektu

Do naszej specyfikacji i implementacji warto przenieść:

- `health check` dla konfiguracji API, playlist, vaulta i emaila,
- timestamp links w finalnej notatce i transkrypcie,
- Markdown frontmatter,
- playlistę jako kolejkę wejściową,
- przenoszenie filmu do `Transcript Done`,
- czytelny pełny transkrypt jako osobny plik Markdown,
- analizę, która zachowuje szczegóły zamiast nadmiernie skracać,
- szablon finalnej notatki oparty o sekcje, nie tabele.

Nie włączamy bezpośrednio technologii z tych projektów do naszego workflow. Zostajemy przy C#/.NET i traktujemy te projekty jako źródła wzorców projektowych.

## 17. Źródła do weryfikacji

1. ElevenLabs Speech to Text documentation: https://elevenlabs.io/docs/overview/capabilities/speech-to-text
2. ElevenLabs Speech to Text API reference: https://elevenlabs.io/docs/api-reference/speech-to-text/convert
3. ElevenLabs API pricing: https://elevenlabs.io/pricing/api
4. ElevenLabs changelog - `source_url` for Speech to Text: https://elevenlabs.io/docs/changelog/2026/4/1
5. OpenAI API pricing: https://openai.com/api/pricing/
6. YouTube Data API playlistItems: https://developers.google.com/youtube/v3/docs/playlistItems
7. YouTube Terms of Service: https://www.youtube.com/t/terms
