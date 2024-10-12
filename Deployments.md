## Coroczna aktualizacja konfiguracji VPN AGH 
Deploymenty używają VPN AGH do wrzucania na serwer plików zbudowanej strony. Dzieje się to przy każdym mergu do deva/mastera (full deploy) oraz przy każdej aktualizacji treści w wordpressie (deploy tylko frontendu).

### Aktualizacja
1. Wejdź na stronę [panelu AGH](https://panel.agh.edu.pl/) i zaloguj się na konto koła (hasło jak do konta pocztowego)<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/c3058ee0-16fc-4dc3-ba15-0fc9c637e58c)
1. Przejdź do sekcji `VPN AGH` i kliknij `Pobierz konfigurację VPN na rok akademicki x/y`<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/97275204-3481-4280-8006-8cdbf0cf9c5b)
1. Otwórz pobrany plik w dowolnym edytorze tekstowym
1. Wytnij tekst znajdujący się pomiędzy `<tls-auth>` a `</tls-auth>`<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/57fcf5e6-4a58-4379-bb9a-79413eab7bb5)
1. Skasuj również `<tls-auth>` i `</tls-auth>`<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/98c85f6a-3616-4268-a96d-dad451291b5a)
1. Wejdź do ustawień repo, w panelu po lewej wybierz "Secrets and variables" > "Actions"<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/a99828e7-e02f-4782-890f-3c1a4630cc7a)
1. Zjedź do sekcji "Repository secrets" i znajdź sekret o nazwie `OVPN_TLS_AUTH_KEY`. Kliknij "Edit"<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/f9266de0-da0f-4052-b873-4611f253bcff)
1. Jako nową wartość sekretu wklej tekst wycięty w kroku 4 z pliku konfiguracyjnego<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/e569775d-8afe-45b4-bb0a-5784ac43f019)<br/>
**WAŻNE** wklejona tutaj wartość **nie powinna** zawierać linijek z `<tls-auth>` i `</tls-auth>`
1. Zapisz zmiany
1. Wróć do pliku pobranego z panelu AGH, tym razem wytnij wartość znajdującą się pomiędzy `<key>` a `</key>`<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/bce5a787-1e90-47fc-a9c0-1629df0b573c)
1. Wklej wyciętą wartość do sekretu repozytorium `OVPN_CLIENT_KEY` (procedura taka sama jak z poprzednim secretem)<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/f0ad2341-90ea-40a4-b515-e8753ebf5d73)<br/>
**WAŻNE** wartość również **nie powinna** zawierać tagów `<key>` oraz `</key>`
1. Zapisz plik konfiguracyjny VPN. Finalna zawartość pliku powinna wyglądać mniej więcej w ten sposób<br/>
![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/130c2ac4-0efc-41f2-981a-c7d5e79ca1b4)
1. Gotowy plik wrzuć do repo do ścieżki określonej przez zmienną repozytorium `OVPN_CONFIG_FILE` (obecnie to `.github/workflows/agh-vpn.ovpn`)
1. Zacommituj zmianę, po zmergowaniu zmiany do deva deployment powinien przejść jak należy
1. Potem aby zaktualizować produkcję, wykonaj merge dev -> master