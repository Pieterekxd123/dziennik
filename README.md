# Dziennik – aplikacja na telefon

Mobilna aplikacja do dziennika eduVULCAN: plan lekcji ze zmianami, sprawdziany i zadania z opisami,
oceny z wagami i średnią ważoną, nowe oceny, frekwencja, nieobecności, uwagi i dni wolne.

Dane pobiera na żywo serwer na Cloudflare Workers (folder `worker` obok tego repozytorium). W tym repozytorium
nie ma żadnych danych ucznia ani haseł. Dostęp do serwera chroni hasło aplikacji.

Wdrożenie i aktualizacja: `wdroz.ps1` w folderze nadrzędnym.
