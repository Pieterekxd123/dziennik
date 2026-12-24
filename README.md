# Dziennik – usprawiedliwienia i wiadomości

Mobilna aplikacja do dwóch rzeczy z dziennika eduVULCAN:

- usprawiedliwianie nieobecności: zaległych i przyszłych, całych dni albo pojedynczych lekcji, kilku dni naraz,
- czytanie i wysyłanie wiadomości.

Z dziennikiem łączy się serwer na Cloudflare Workers (folder `worker` obok tego repozytorium). W tym repozytorium
nie ma żadnych danych ucznia ani haseł. Dostęp do serwera chroni hasło aplikacji.
