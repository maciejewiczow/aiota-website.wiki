## Dodawanie nowego bloczku
Instrukcja ta zakłada, że mamy uruchomioną lokalną instancję wordpressa, zgodnie z instrukcją o konfiguracji lokalnego środowiska.

1. Upewniamy się że mamy zainstalowane w vscode rozszerzenie "File template manager":<br/>
   ![extension](https://github.com/AGH-Drone-Engineering/website/assets/37718435/2d8ee176-07cd-428b-8fea-351a978094a7)<br/>
1. Tworzymy nowy podfolder w folderze `Custom blocks/src/blocks`<br/>
   ![newdir](https://github.com/AGH-Drone-Engineering/website/assets/37718435/5a31503e-d28e-4251-9e00-ab7865460af1)<br/>
1. Uzupełniamy folder plikami za pomocą rozszerzenia do templatek<br/>
   ![step3-1](https://github.com/AGH-Drone-Engineering/website/assets/37718435/6792ea57-0135-4577-8df9-f4f0c08a5354)<br/>
   ![step3-2](https://github.com/AGH-Drone-Engineering/website/assets/37718435/cc1bcb08-eb97-49b7-86cc-792dc95bd643)<br/>
   Po zakończeniu działania rozszerzenia folder powinien wyglądać następująco<br/>
   ![image](https://github.com/AGH-Drone-Engineering/website/assets/37718435/ef51e520-48f6-43fc-a66b-2c31843329bb)<br/>
1. Uzupełniamy wymagane przez blok atrybuty - edytor powinien sam podpowiadać odpowiednie pola<br/>
   ![image-5](https://github.com/AGH-Drone-Engineering/website/assets/37718435/0228a143-01af-4749-84a2-e2f4ed9b9601)<br/>
1. Jeżeli atrybuty komponentu wymagają dodatkowej konfiguracji interfejsu edytorskiego, dodajemy ją w pliku `editorConfig.ts`<br/> 
   ![image123123123](https://github.com/AGH-Drone-Engineering/website/assets/37718435/cb47c041-eb0d-42d6-8749-713a0e07a9e4)<br/>
   Np tak<br/>
   ![image-6](https://github.com/AGH-Drone-Engineering/website/assets/37718435/5bf8bbe3-08bf-45c6-b432-4e87e1167e05)<br/>
2. W projekcie "Custom blocks" uruchamiamy komendę `npm start` (lub `npm run build` jeżeli chcemy tylko raz zbudować bloczki i nie planujemy w nich dłużej grzebać). Powinna ona wyprodukować coś co wygląda podobnie do poniższego screenshota
   ![image-1](https://github.com/AGH-Drone-Engineering/website/assets/37718435/076dd45a-c80b-4677-a554-77022c2b5148)<br/>
1. Przechodzimy do projektu "Frontend"
1. Tworzymy nowy podfolder w `blocks/custom`<br/>
   ![image-2](https://github.com/AGH-Drone-Engineering/website/assets/37718435/aa6cf1a5-bce8-45a7-a387-83a2cdf62f27)<br/>
1. Uzupełniamy go templatką podobnie jak w punkcie 3, wybierając grupę "Custom block"<br/>
   ![image-3](https://github.com/AGH-Drone-Engineering/website/assets/37718435/f925ad08-29a5-43c9-b1e5-c80f3bb7b0c3)<br/>
   Po wygenerowaniu plików plik z komponentem powinien wyglądać mniej wiecej tak<br/>
   ![image-4](https://github.com/AGH-Drone-Engineering/website/assets/37718435/6987ab36-3007-4645-bc88-74409e0db96b)<br/>
1. W nowo wygenerowanym pliku z komponentem uzupełniamy query fragment komponentu o skonfigurowane wcześniej w pliku `block.json` atrybuty (IDE samo powinno je podpowiedzieć, ew może być wymagany restart rozszerzenia do graphql aby odświeżyć schema)<br/>
   ![image-7](https://github.com/AGH-Drone-Engineering/website/assets/37718435/0371f99e-b4b7-4336-98f2-c0672bd7c0c0)<br/>
1. Stworzony komponent dopisać do pliku `blocks/index.ts` pod kluczem `Custom<NazwaBloku>`<br/>
   ![image-9](https://github.com/AGH-Drone-Engineering/website/assets/37718435/3e30419e-29b9-446b-82e4-ff18800bfa4b)<br/>
1. Zmienną z fragmentem dopisać do query w pliku `api/queries/getEditorBlocks.ts` w następujący sposób:<br/>
   ![image-10](https://github.com/AGH-Drone-Engineering/website/assets/37718435/de60cf86-ca42-4f8f-ae3e-2450c7bf4918)<br/>
   Na górze dodajemy nazwę zmiennej zawierającej fragment, a na dole nazwę tego fragmentu
2. W folderze Frontend uruchamiamy komendę `npm run predev` aby wygenerować na nowo pliki z definicjami typów Graphqlowych. Powinna ona wyprodukować coś podobnego do tego<br/>
   ![image-8](https://github.com/AGH-Drone-Engineering/website/assets/37718435/ab211e07-639c-4d90-9605-5033eedc5424)<br/>
1. Teraz już możemy użyć atrybutów bloku w komponencie<br/>
   ![image-11](https://github.com/AGH-Drone-Engineering/website/assets/37718435/3887390f-4dcc-4be5-8356-7762556307e1)<br/>
1. Na końcu uzupełniamy argumenty do story nowego bloczka<br/>
   ![image-12](https://github.com/AGH-Drone-Engineering/website/assets/37718435/8827704f-9779-4da1-bb98-e42aaf9bb384)<br/>
1. Aby przetestować wygląd nowego bloczka wchodzimy na jakąś stronę/post w edytorze wordpressowym, klikamy plusik i jeśli zrobiliśmy wszystko poprawnie to powinniśmy być w stanie znaleźć tutaj nasz nowy bloczek
   ![image-13](https://github.com/AGH-Drone-Engineering/website/assets/37718435/32f4672a-7d58-4961-b5c4-03501b762222)<br/>
1. Pojawi się interfejs edytorski bloczka, stworzony na podstawie definicji atrybutów oraz konfiguracji z `editorConfig.ts`<br/>
   ![image-14](https://github.com/AGH-Drone-Engineering/website/assets/37718435/ef61fd57-16fb-4d9f-96f3-e47837c480eb)<br/>
1. Klikamy "update" i przechodzimy do uruchomionego projektu frontendowego, odpalamy w nim stronę na której dodaliśmy bloczek i oglądamy nasz nowy bloczek<br/>
   ![image-15](https://github.com/AGH-Drone-Engineering/website/assets/37718435/786ee4b9-5695-4a3d-bf62-fdd39ca8c8ed)