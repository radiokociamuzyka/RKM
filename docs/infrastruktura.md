# Jak to działa

Zasada: **zbieraj w jednym miejscu, pokazuj w innym.**

1. **Obserwator.** Raz dziennie automat w
   [.github](https://github.com/radiokociamuzyka/.github) uruchamia
   [gitrecon](https://github.com/Sarverott/gitrecon) i zapisuje publiczne repozytoria
   i zdarzenia jako JSON na gałęzi
   [`data`](https://github.com/radiokociamuzyka/.github/tree/data).
2. **Strona główna.** [radiokociamuzyka.github.io](https://radiokociamuzyka.github.io/) czyta
   te dane, gdy jest budowana: przy każdym wdrożeniu i co poniedziałek. To strona
   statyczna, więc liczby są tak świeże jak ostatnie budowanie. Zdarzenia są liczone,
   bez wskazywania osób.
3. **Media.** Duże pliki, na przykład model 3D kota, leżą w
   [kontenerze na Hugging Face](https://huggingface.co/buckets/Sarverott/mediacontainer),
   a nie w gicie. Git trzyma ich spis z sumami kontrolnymi.
4. **Dokumentacja.** Tę stronę buduje MkDocs na Read the Docs z katalogu `docs/`
   repozytorium [RKM](https://github.com/radiokociamuzyka/RKM).

Uwaga: pakiet `gitrecon` w npm należy do kogoś innego. Nasz instaluje się z gita.
