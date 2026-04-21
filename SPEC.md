# YouTube to Obsidian - specyfikacja robocza

## 1. Cel projektu

Celem projektu jest stworzenie lokalnego pipeline'u, który zamienia wartościowe filmy z YouTube w trwałe, uporządkowane notatki Markdown w Obsidianie.

System ma służyć nie tylko do archiwizacji transkryptów, ale także do budowania osobistej bazy wiedzy, która może być później rozwijana przez agentów AI w stylu LLM Wiki.

## 2. Główne założenia

1. Źródłem wejściowym są filmy z YouTube.
2. Wynik ma trafiać do vaulta Obsidiana jako plik Markdown.
3. Priorytetem jest jakość transkrypcji i użyteczność notatki.
4. System powinien być wygodny również z Androida.
5. Pipeline powinien zapisywać artefakty pośrednie, aby dało się ponawiać wybrane etapy bez zaczynania od zera.
6. Domyślnym silnikiem transkrypcji ma być ElevenLabs Scribe v2.
7. Pierwszym testowanym sposobem transkrypcji ma być bezpośrednie użycie `source_url` w ElevenLabs Scribe v2.
8. Jeśli `source_url` dla YouTube zadziała stabilnie, projekt nie będzie implementował alternatywnych ścieżek pobierania audio w MVP.
9. Analiza transkryptu może być wykonywana przez Codex CLI albo przez OpenAI API. Decyzja zależy od stabilności, wygody automatyzacji i realnego kosztu streszczania.

## 3. Rekomendowany MVP

Najprostsza wersja startowa:

1. użytkownik podaje URL filmu YouTube,
2. program wysyła URL filmu do ElevenLabs Scribe v2 przez `source_url`,
3. zapisuje surową odpowiedź transkrypcji jako JSON,
4. uruchamia etap segmentacji i streszczenia,
5. generuje notatkę Markdown,
6. zapisuje ją do wskazanego katalogu vaulta Obsidiana.

Rekomendowany pierwszy wariant techniczny:

```text
URL YouTube
  -> Scribe v2 przez source_url
  -> raw transcript JSON
  -> Codex CLI / LLM API
  -> Markdown
  -> Obsidian vault
```

Na tym etapie nie projektujemy równoległych wariantów pobierania audio. Jeśli test `source_url` nie przejdzie, wtedy wrócimy do decyzji o fallbacku.

## 4. Źródło filmów

### Opcja A - ręczne podanie URL-a

Program przyjmuje pojedynczy URL filmu jako argument komendy.

Przykład:

```powershell
ytobsidian transcribe "https://www.youtube.com/watch?v=..."
```

Plusy:

1. najprostsze MVP,
2. brak konieczności konfiguracji YouTube Data API,
3. szybkie testowanie całego pipeline'u,
4. mniej problemów z OAuth.

Minusy:

1. brak naturalnej kolejki filmów,
2. gorsza wygoda z Androida,
3. użytkownik musi ręcznie uruchamiać przetwarzanie dla każdego filmu,
4. trudniej śledzić status wielu materiałów.

Ocena:

Dobre jako pierwszy krok techniczny. Pozwala przetestować transkrypcję, analizę i generowanie Markdown bez budowania całej automatyzacji.

### Opcja B - dedykowana playlista YouTube

Użytkownik dodaje filmy do playlisty, np. `For Transcript`. Program cyklicznie sprawdza playlistę, wykrywa nowe filmy i przetwarza je.

Możliwe playlisty:

1. `For Transcript`,
2. `Transcript Done`,
3. `Transcript Error`.

Plusy:

1. bardzo wygodne z Androida,
2. działa niezależnie od przeglądarki,
3. playlista staje się naturalną kolejką wejściową,
4. łatwo dodawać filmy w trakcie zwykłego korzystania z YouTube,
5. można automatycznie przenosić filmy po przetworzeniu.

Minusy:

1. wymaga YouTube Data API,
2. wymaga OAuth i uprawnień do zarządzania playlistami,
3. większa złożoność MVP,
4. trzeba przechowywać lokalny stan przetwarzania,
5. YouTube API ma limity i własne zasady użycia.

Ocena:

Najlepszy wariant docelowy, ale niekoniecznie najlepszy pierwszy krok. Warto zacząć od URL-a, a playlistę dodać po potwierdzeniu jakości transkrypcji i streszczeń.

## 5. Dostarczenie materiału do transkrypcji

### Wariant startowy - Scribe v2 przez `source_url`

ElevenLabs Speech to Text API obsługuje parametr `source_url`, który według dokumentacji pozwala transkrybować URL audio lub wideo, w tym URL-e YouTube, TikTok i innych serwisów hostujących wideo. To jest najciekawsza ścieżka dla tego projektu, bo pozwala pominąć lokalne pobieranie audio.

Uwaga: starszy parametr `cloud_storage_url` jest oznaczony jako deprecated i dotyczy przede wszystkim bezpośrednich HTTPS URL-i do plików, np. S3, Google Cloud Storage, Cloudflare R2 albo CDN. Dla YouTube właściwym parametrem do testu jest `source_url`.

Plusy:

1. najprostszy pipeline,
2. brak lokalnego pobierania audio,
3. brak konieczności konfigurowania `ffmpeg`,
4. mniej plików tymczasowych,
5. potencjalnie mniej kodu i mniej punktów awarii.

Minusy:

1. trzeba empirycznie sprawdzić niezawodność dla filmów YouTube,
2. filmy prywatne, ograniczone wiekowo lub niedostępne publicznie mogą nie działać,
3. mniejsza kontrola nad jakością i formatem audio,
4. trudniej cache'ować audio lokalnie,
5. przy zmianach po stronie YouTube lub ElevenLabs ten wariant może być bardziej kruchy.

Ocena:

To jest jedyny wariant implementowany w pierwszym spike'u. Jeśli zadziała stabilnie na realnych filmach, nie budujemy lokalnego pobierania audio w MVP.

### Wariant awaryjny - `yt-dlp` + lokalny plik audio

Ten wariant zostaje tylko jako plan awaryjny na wypadek, gdyby `source_url` nie działał stabilnie. Program pobierałby audio z filmu przy użyciu `yt-dlp`, opcjonalnie konwertował je przez `ffmpeg`, a następnie wysyłał plik audio do Scribe v2.

Plusy:

1. pełna kontrola nad formatem audio,
2. możliwość lokalnego cache'owania,
3. łatwiejsze ponawianie transkrypcji bez ponownego pobierania filmu,
4. większa kontrola nad błędami,
5. można zachować audio jako artefakt debugowy.

Minusy:

1. dodatkowe zależności: `yt-dlp` i często `ffmpeg`,
2. więcej kodu,
3. potencjalne problemy z YouTube i zmianami w extractorach,
4. większa odpowiedzialność za pliki tymczasowe,
5. trzeba pilnować miejsca na dysku.

Ocena:

Bardziej kontrolowalny technicznie, ale nie implementować go, dopóki test `source_url` nie pokaże realnego problemu.

## 6. Transkrypcja - ElevenLabs Scribe v2

Domyślnym silnikiem transkrypcji powinien być ElevenLabs Scribe v2.

Uzasadnienie:

1. bardzo dobra jakość transkrypcji,
2. obsługa ponad 90 języków,
3. word-level timestamps,
4. diarization do 32 mówców,
5. keyterm prompting,
6. dynamiczne tagowanie zdarzeń audio,
7. korzystne limity plików względem wielu alternatyw.

Rekomendowane ustawienia startowe:

```text
model_id: scribe_v2
diarize: true
timestamps_granularity: word
language_code: null albo ustawione jawnie, np. pl/en
tag_audio_events: true
num_speakers: null, chyba że użytkownik zna liczbę rozmówców
```

Warto zapisywać pełną odpowiedź JSON z API, ponieważ zawiera ona słowa, timestampy, typ tokenu i identyfikator mówcy.

### Ograniczenia długości i rozmiaru

Według dokumentacji ElevenLabs Speech to Text API obsługuje:

1. pliki do 3 GB przy uploadzie przez `file`,
2. do 10 godzin audio/wideo w trybie standardowym, czyli `use_multi_channel=false`,
3. do 1 godziny w trybie multichannel, czyli `use_multi_channel=true`,
4. `cloud_storage_url` do 2 GB, ale ten parametr jest deprecated,
5. `source_url` dla hostowanych audio/wideo oraz URL-i YouTube/TikTok/innych serwisów wideo.

Dla naszego MVP zakładamy tryb standardowy, bez multichannel. To oznacza, że typowe filmy YouTube, nawet 1-3 godzinne, nie powinny wymagać ręcznego dzielenia na części.

Ważne: ElevenLabs informuje też, że pliki dłuższe niż 8 minut są wewnętrznie dzielone i transkrybowane równolegle. Czyli chunking techniczny po stronie klienta nie jest potrzebny w typowym przypadku.

Kiedy dzielenie mogłoby być potrzebne:

1. film trwa ponad 10 godzin,
2. `source_url` zwraca błąd dla konkretnego filmu,
3. chcemy osobno kontrolować koszt, retry albo zakres transkrypcji,
4. endpoint zachowuje się inaczej dla bardzo długich YouTube URL-i niż dla uploadu pliku.

Decyzja dla MVP:

Nie implementować dzielenia audio na części. Najpierw przetestować `source_url` na kilku filmach o różnej długości: krótki film, około 1h, około 2-3h. Jeśli wszystkie przejdą, chunking zostaje poza zakresem.

## 7. Keyterm prompting

Scribe v2 obsługuje keyterm prompting, czyli podanie listy słów i fraz, które model ma szczególnie dobrze rozpoznawać.

Przykłady:

1. nazwiska,
2. nazwy firm,
3. nazwy projektów,
4. terminy techniczne,
5. nazwy narzędzi,
6. skróty i akronimy.

Plusy:

1. poprawia jakość transkrypcji trudnych nazw,
2. może być bardzo przydatne dla filmów technicznych,
3. można budować listy keyterms per temat albo per kanał.

Minusy:

1. dodatkowy koszt,
2. trzeba utrzymywać listy terminów,
3. zbyt szeroka lista może dawać słabszy efekt niż dobrze dobrane słowa.

Ocena:

Poza zakresem MVP. Nie projektujemy teraz keyterms, konfiguracji per kanał ani dopłat z tym związanych. Można wrócić do tego później, jeśli transkrypcje będą regularnie myliły nazwy własne albo terminy techniczne.

## 8. Analiza transkryptu

Po transkrypcji potrzebne są dwa główne etapy:

1. segmentacja tematyczna,
2. globalne streszczenie filmu.

Segmentacja nie powinna być mechanicznym dzieleniem co kilka minut. Granice segmentów powinny wynikać ze zmiany tematu, argumentu, przykładu lub perspektywy rozmówców.

### Opcja A - Codex CLI

Codex CLI może być uruchamiany nieinteraktywnie przez `codex exec`. Transkrypt można przekazać przez plik lub stdin, a wynik zapisać do Markdown albo JSON.

Przykładowy kierunek:

```powershell
Get-Content .\transcript.txt -Raw | codex exec --skip-git-repo-check "Podziel ten transkrypt na segmenty tematyczne i przygotuj streszczenie w Markdown."
```

Plusy:

1. może wykorzystać istniejący dostęp przez ChatGPT/Codex,
2. potencjalnie niższy koszt niż osobne wywołania OpenAI API,
3. wygodne w lokalnym pipeline,
4. łatwe eksperymentowanie z promptami,
5. obsługuje tryb nieinteraktywny i output do pliku.

Minusy:

1. mniej standardowe jako backend aplikacji,
2. zależy od lokalnej konfiguracji i zalogowania Codex CLI,
3. może być mniej stabilne w pełnej automatyzacji,
4. przy logowaniu przez API key oszczędność może zniknąć,
5. trzeba sprawdzić limity i zachowanie na długich transkryptach,
6. Codex jest narzędziem agentowym, a nie czystą usługą summarization API.

Ocena:

Bardzo dobry kandydat do lokalnego MVP i oszczędzania kosztów. Trzeba jednak potraktować go jako wymienny adapter, a nie jedyny możliwy silnik analizy.

Nie trzeba się przy nim upierać. Jeśli OpenAI API okaże się tanie przy tym wolumenie, może być lepsze jako stabilniejszy i łatwiejszy do automatyzacji wariant.

### Opcja B - OpenAI API

Program wywołuje bezpośrednio API modelu tekstowego, np. przez Responses API, i prosi o segmentację oraz streszczenie.

Plusy:

1. bardziej przewidywalne dla automatyzacji,
2. łatwiejsze testowanie i logowanie,
3. łatwiejsze wymuszanie structured outputs,
4. brak zależności od lokalnego stanu Codex CLI,
5. dobre dla docelowej wersji produkcyjnej.

Minusy:

1. koszt tokenów,
2. konieczność obsługi limitów kontekstu,
3. trzeba projektować chunking dla długich transkryptów,
4. wymaga klucza API i konfiguracji billingowej.

Ocena:

Najbardziej stabilny wariant docelowy, jeśli projekt ma działać regularnie i bez ręcznego doglądania.

### Orientacyjny koszt analizy przez OpenAI API

Na podstawie aktualnego cennika OpenAI:

1. `gpt-5.4-mini`: 0,75 USD / 1M tokenów input, 4,50 USD / 1M tokenów output,
2. `gpt-5.4`: 2,50 USD / 1M tokenów input, 15,00 USD / 1M tokenów output,
3. Batch API może obniżyć koszt o 50%, jeśli analiza może działać asynchronicznie.

Przykładowy koszt dla jednego dłuższego filmu:

```text
Założenie:
  input transcript + prompt: 40 000 tokenów
  output summary + segmenty: 8 000 tokenów

gpt-5.4-mini:
  input:  40 000 * 0,75 / 1 000 000 = 0,030 USD
  output:  8 000 * 4,50 / 1 000 000 = 0,036 USD
  razem: około 0,066 USD

gpt-5.4:
  input:  40 000 * 2,50 / 1 000 000 = 0,100 USD
  output:  8 000 * 15,00 / 1 000 000 = 0,120 USD
  razem: około 0,220 USD
```

Wniosek:

Koszt samego streszczenia i segmentacji przez API prawdopodobnie nie będzie duży przy kilkunastu lub kilkudziesięciu filmach miesięcznie. Główny koszt pozostaje po stronie transkrypcji, a nie analizy tekstowej. Codex CLI nadal może być wygodny, ale OpenAI API jest realną i niedrogą alternatywą.

## 9. Proponowana struktura wyniku Markdown

Każdy film powinien tworzyć jeden główny plik Markdown w Obsidianie.

Proponowany układ:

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
analysis_engine: "codex_cli"
language: "pl"
status: done
tags:
  - youtube
  - transcript
---

# Tytuł filmu

## Link

https://www.youtube.com/watch?v=...

## Global Summary

Kilka akapitów streszczenia.

## Key Takeaways

- Najważniejszy wniosek 1
- Najważniejszy wniosek 2
- Najważniejszy wniosek 3

## Timeline

| Czas | Segment | Streszczenie |
| --- | --- | --- |
| 00:00:00-00:04:32 | Postawienie tezy | ... |

## Segments

### 00:00:00-00:04:32 - Postawienie tezy

Opis segmentu.

Boundary reason: dlaczego tutaj kończy się segment.

## Transcript

### 00:00:00

Speaker 1: ...
Speaker 2: ...
```

## 10. Artefakty pośrednie

Warto zapisywać artefakty pośrednie dla każdego filmu.

Przykładowa struktura katalogu:

```text
data/
  videos/
    VIDEO_ID/
      metadata.json
      transcript.raw.json
      transcript.readable.md
      analysis.segments.json
      note.md
      audio.mp3
```

Audio może być opcjonalne. Jeśli używany jest bezpośredni URL do Scribe v2, plik audio nie musi istnieć.

Plusy zapisywania artefaktów:

1. łatwiejszy debug,
2. możliwość ponownego generowania notatki bez ponownej transkrypcji,
3. możliwość zmiany promptu i regeneracji analizy,
4. większa odporność na błędy,
5. łatwiejsze śledzenie kosztów.

Minusy:

1. więcej plików,
2. trzeba zarządzać katalogami,
3. potencjalnie większe zużycie dysku,
4. trzeba uważać, aby nie synchronizować dużych lub prywatnych artefaktów do Obsidiana.

## 11. Stan przetwarzania

System powinien wiedzieć, które filmy były już przetwarzane.

### Opcja A - plik JSON

Przykład:

```json
{
  "videos": {
    "abc123": {
      "status": "done",
      "processed_at": "2026-04-21T10:00:00",
      "note_path": "Sources/YouTube/Tytul.md"
    }
  }
}
```

Plusy:

1. prosty,
2. czytelny,
3. dobry dla MVP,
4. łatwy do ręcznej edycji.

Minusy:

1. gorzej skaluje się przy większej liczbie filmów,
2. trudniejsza obsługa współbieżności,
3. łatwiej uszkodzić plik.

### Opcja B - SQLite

Plusy:

1. solidniejsze śledzenie statusów,
2. łatwe filtrowanie,
3. dobre dla większej liczby filmów,
4. naturalne logowanie błędów i prób ponowienia.

Minusy:

1. więcej kodu,
2. mniej czytelne ręcznie,
3. niepotrzebne na samym początku.

Ocena:

MVP powinien zacząć od JSON. SQLite warto dodać, gdy pipeline będzie działał regularnie.

## 12. Przenoszenie filmów między playlistami

W wariancie playlistowym program może po sukcesie przenosić film z `For Transcript` do `Transcript Done`.

Technicznie może to oznaczać:

1. dodanie filmu do playlisty `Transcript Done`,
2. usunięcie konkretnego `playlistItem` z playlisty `For Transcript`.

Plusy:

1. playlista wejściowa pozostaje czysta,
2. łatwo widzieć, co już zostało przetworzone,
3. naturalne zarządzanie kolejką.

Minusy:

1. wymaga szerszych uprawnień OAuth,
2. ryzyko błędnego usunięcia elementu playlisty,
3. dodatkowe przypadki błędów,
4. trzeba dobrze rozróżniać video ID i playlist item ID.

Ocena:

Nie robić w pierwszym MVP. Najpierw tylko czytać playlistę i zapisywać lokalny status. Przenoszenie dodać później.

## 13. Proponowane etapy implementacji

### Etap 1 - spike techniczny

Cele:

1. sprawdzić transkrypcję publicznego filmu przez Scribe v2 i `source_url`,
2. sprawdzić stabilność `source_url` na kilku typach filmów: krótki film, około 1h, około 2-3h,
3. zapisać raw JSON,
4. sprawdzić, czy odpowiedź zawiera oczekiwane timestampy i diarization,
5. ręcznie wygenerować Markdown z transkryptu,
6. sprawdzić `codex exec` oraz wariant OpenAI API na krótkim i średnim transkrypcie.

Wynik:

Decyzja, czy `source_url` jest wystarczająco stabilny. Jeśli tak, nie implementujemy lokalnego pobierania audio w MVP.

### Etap 2 - MVP dla pojedynczego URL-a

Funkcje:

1. komenda `transcribe-url`,
2. konfiguracja ścieżki vaulta,
3. wywołanie Scribe v2,
4. zapis artefaktów,
5. wygenerowanie Markdown,
6. podstawowe logowanie błędów.

### Etap 3 - analiza transkryptu

Funkcje:

1. prompt do segmentacji,
2. prompt do global summary,
3. opcjonalny JSON schema dla segmentów,
4. test Codex CLI,
5. test OpenAI API,
6. wybór jednego adaptera do MVP.

### Etap 4 - playlista YouTube

Funkcje:

1. konfiguracja playlisty wejściowej,
2. odczyt nowych filmów,
3. lokalny status przetwarzania,
4. retry błędów,
5. opcjonalne przeniesienie do `Transcript Done`.

### Etap 5 - poprawki jakościowe

Funkcje:

1. lepsze szablony Markdown,
2. generowanie tagów,
3. wiki-linki,
4. indeksy tematyczne,
5. integracja z późniejszym LLM Wiki,
6. ewentualny powrót do keyterms, jeśli pojawi się realna potrzeba jakościowa.

## 14. Najważniejsze ryzyka

1. Bezpośrednie transkrybowanie YouTube URL-i przez Scribe v2 jest nową funkcją i może być mniej stabilne dla części filmów.
2. Codex CLI może nie być wystarczająco przewidywalny jako backend automatycznego pipeline'u.
3. Długie transkrypty mogą wymagać chunkingu przed analizą.
4. Diarization może nie zawsze dobrze rozpoznawać mówców.
5. YouTube Data API i OAuth dodają złożoność.
6. Format notatek może wymagać kilku iteracji, zanim będzie naprawdę wygodny w Obsidianie.
7. Trzeba rozdzielić katalog artefaktów roboczych od katalogu notatek w vaultcie.

## 15. Rekomendacja na teraz

Najrozsądniejsza ścieżka:

1. zostawić `description.md` jako zapis luźnej rozmowy,
2. potraktować ten plik jako roboczą specyfikację,
3. najpierw zrobić spike z kilkoma filmami i Scribe v2 przez `source_url`,
4. jeśli `source_url` działa stabilnie, nie budować alternatywnego pobierania audio,
5. sprawdzić `codex exec` oraz OpenAI API jako silnik segmentacji i streszczenia,
6. dopiero potem budować pełną obsługę playlisty.

Rekomendowany MVP:

```text
Pojedynczy YouTube URL
  -> ElevenLabs Scribe v2 przez source_url
  -> zapis raw JSON
  -> Codex CLI albo OpenAI API do segmentacji i summary
  -> Markdown
  -> Obsidian
```

Jeśli Codex CLI okaże się niestabilny, należy zachować ten sam interfejs analizy, ale pod spodem przełączyć adapter na OpenAI API.

## 16. Podobne projekty i inspiracje

Te linki warto zachować, bo pokazują, jak inni rozwiązują podobny problem. Większość z nich opiera się na pobieraniu istniejących transkryptów YouTube, Whisperze albo klasycznym LLM API. Nasz projekt różni się tym, że ma być quality-first i zaczynać od Scribe v2.

1. `steipete/summarize`: https://github.com/steipete/summarize
   CLI do streszczania URL-i, YouTube, podcastów i plików. Obsługuje różne ścieżki transkrypcji i formatowanie do Markdown.

2. `ardakalayci/ytsummarizer`: https://github.com/ardakalayci/ytsummarizer
   Plugin Obsidiana do pobierania transkryptów YouTube i generowania streszczeń przez OpenAI.

3. `ozdemir08/youtube-video-summarizer`: https://github.com/ozdemir08/youtube-video-summarizer
   Plugin / projekt generujący z transkryptu YouTube notatkę do Obsidiana.

4. `rmccorkl/tubesage`: https://github.com/rmccorkl/tubesage
   Obsidian plugin do transkryptów YouTube, streszczeń LLM i timestampowanych notatek.

5. `lifesized/youtube-transcriber`: https://github.com/lifesized/youtube-transcriber
   Narzędzie do przygotowania LLM-ready transcript z YouTube i podcastów. Ma tryb Lite na napisach oraz Full z fallbackiem Whisper/diarization.

6. `lstrzepek/obsidian-yt-transcript`: https://github.com/lstrzepek/obsidian-yt-transcript
   Plugin Obsidiana do pracy z transkryptami YouTube.

7. `prateekjain24/TubeScribe`: https://github.com/prateekjain24/TubeScribe
   CLI do YouTube -> audio -> Whisper/whisper.cpp -> JSON/SRT. Przydatne jako punkt odniesienia dla lokalnego pipeline'u, choć nie jest naszym preferowanym kierunkiem.

8. n8n workflow: https://n8n.io/workflows/3886-send-youtube-video-summaries-to-obsidian-via-dropbox/
   Przykład automatyzacji: playlista YouTube -> transcript -> OpenAI -> notatka Obsidian przez Dropbox.

9. YouTube Transcript to Obsidian skill: https://mcpmarket.com/tools/skills/youtube-transcript-to-obsidian
   Przykład skillowego podejścia do zamiany transkryptu YouTube na Markdown do Obsidiana.

## 17. Źródła do weryfikacji

1. ElevenLabs Speech to Text documentation: https://elevenlabs.io/docs/overview/capabilities/speech-to-text
2. ElevenLabs Speech to Text API reference: https://elevenlabs.io/docs/api-reference/speech-to-text/convert
3. ElevenLabs API pricing: https://elevenlabs.io/pricing/api
4. ElevenLabs changelog - `source_url` for Speech to Text: https://elevenlabs.io/docs/changelog/2026/4/1
5. OpenAI API pricing: https://openai.com/api/pricing/
6. Codex CLI documentation: https://developers.openai.com/codex/cli
7. Codex non-interactive mode: https://developers.openai.com/codex/noninteractive
8. Codex authentication: https://developers.openai.com/codex/auth
9. YouTube Data API playlistItems: https://developers.google.com/youtube/v3/docs/playlistItems
10. YouTube Data API captions.download: https://developers.google.com/youtube/v3/docs/captions/download
11. YouTube Terms of Service: https://www.youtube.com/t/terms
12. yt-dlp repository: https://github.com/yt-dlp/yt-dlp
