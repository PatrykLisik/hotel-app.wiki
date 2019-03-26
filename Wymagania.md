# Wymagania

## Kontekst funkcjonowania

System będzie służył do zarządzania hotelem. Użytkownikami systemu będą: administrator, manager, pracownicy recepcji oraz klienci, a także goście (osoby nie posiadające konta w systemie). Poszczególni użytkownicy będą mieli możliwość komunikacji ze sobą.

**Backed**: Node.js + express.js

**Strona**: vue.js

**Android**: kotlin(Android studio)

## Charakterystyka użytkowników

**Administrator** – posiada szczegółową wiedzę na temat funkcjonowania systemu, dzięki czemu w razie awarii, potrafi szybko poradzić sobie z zaistniałą sytuacją.  

**Manager** –  posiada ogólną wiedzę na temat systemu, potrafi przeprowadzić podstawowe operacje w systemie, odpowiada za marketing. 
 
**Recepcjonista** – posiada ogólną wiedzę na temat systemu, potrafi przeprowadzić podstawowe operacje w systemie, udzielić klientowi informacji na temat aktualnej oferty hotelu. Odpowiada za przyjmowanie opłat oraz kontakt z klientem.

**Klient** – posiada ograniczony dostęp do systemu, który umożliwia przeglądanie oferty hotelu, rezerwację pokoju oraz rezygnację z dokonanej rezerwacji lub dokonanie opłaty. Jest to osoba pełnoletnia (bądź osoba posiadająca zgodę opiekuna prawnego na wynajęcie pokoju). 

**Gość** – osoba niezarejestrowana w systemie. Ma możliwość przeglądania listy dostępnych pokoi oraz dokonania rejestracji w systemie. 

## Główne funkcje produktu

Administrator:
* dodaje i usuwa pracowników,  
* edytuje dane pracowników,  
* wprowadza i usuwa pokoje do/z bazy,
* edytuje parametr pokoi w bazie.

Manager:  
* tworzy i usuwa akcje promocyjne,  
* edytuje akcje promocyjne,  
* wprowadza i edytuje ceny pokoi.  
 
Recepcjonista:  
* dodaje i anuluje rezerwacje,
* modyfikuje dane rezerwacji, 
* przegląda aktualne rezerwacje i obłożenia pokoi, 
 

Klient:  
* wprowadza i edytuje swoje dane osobowe,  
* przegląda listę dostępnych pokoi, 
* rezerwuje i anuluje rezerwację za pokój,  
* edytuje rezerwację za pokój, 
* dokonuje opłat za wynajęty pokój,   
* przegląda historię rezerwacji,    

Gość:  
* rejestruje się w systemie,  
* przegląda listę dostępnych pokoi

## Wymagania funkcjonalne

1. Rejestracja w systemie
1. Logowanie do systemu
1. Modyfikowanie danych osobowych
1. Dodawanie i usuwanie pracownika
1. Edytowanie danych pracownika
1. Dodawanie i usuwanie pokoi z bazy
1. Dodawanie i edycja cen pokoi
1. Edytowanie parametrów pokoi
1. Dodawanie i usuwanie akcji promocyjnych
1. Modyfikowanie akcji promocyjnych
1. Dodawanie i anulowanie rezerwacji
1. Modyfikowanie rezerwacji
1. Przeglądanie aktualnych rezerwacji i obłożenia pokoi
1. Przeglądanie historii rezerwacji
1. Dokonanie płatności
1. Wydrukowanie/przesłanie rachunku za pobyt
1. Wysłanie formularza kontaktowego
1. Wysłanie wiadomości e-mail potwierdzającej dokonanie rezerwacji


![Diagram przypadków użycia](http://www.plantuml.com/plantuml/svg/bLJDJjmm4BxdAKPxOW_GUrK14Zn0rQhdQk8CmR7ZYHnRRjpsqWlFW7WChjpOVQ_6mM99obQxjsI-dvcnntFPExJEjxhGTEF0CLXPtpgef2NX99kYLz9qQB653eN2chwwGHCa64sjgK3Xs4BDsuVD7M0FmlSk1rSHDTSSq0pWjq-3KnoCLAj46u6QgkyJ-yqtdFuwXocOFR1gfP6zipZ-vLYB1clAVwaKwaJ3YOL5yLePh6xPaOP0PIyTVS2kM_qi05xIdC99v195X8uLDxH-1ranJ1P-DQBlHU7JsSY-7HEpbGYbhmQZ_1e-0lrmPAh_gJekjUoL943bXc360nJoC6dDLPHc07O1hP08-GZcybqtwHPyC-lGk_3yQ2CeDev7P1c1qxDpE84A3G7tN78WkFhoxHfI2cc4zXNjKr6BKizuYxFEROIXb6IduFDZiwkztoUuaTfPtun1S4CdwGNrnoc39AscmyvockiNPMM3R1havbvG0x5gDlURkqEKBJcBswUZabIi808hWuV8D5VFZq7X1IpOEo0phz6s70WCTjmSrFTL7A15A54hDXT7A4J4naWranIZQFRMHxgbI3QWQ31VnpHcwtUOGKJQFXX9JHy9NdMqtklgcrnQeYnZULWNFIoc5hlj7zpSPUxIOSPTWlcLsqWA8t1dnj5PlpxF0lQsFjO_Nscmcum-3hrJSjO-_2D8YiyMHTgsOfXS4sknInCffQKzX6p3BOktdBny4tX5PfXAbpEa-5rSagbyg_y2)
