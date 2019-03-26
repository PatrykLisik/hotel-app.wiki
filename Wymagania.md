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


![Diagram przypadków użycia](http://www.plantuml.com/plantuml/svg/bLIzRjim4Dxr50TFyU1qBueaGF80HOlEnOcwA1Gfda1HOCMsIvSyGv37o9ejzdjLj8d4LEF2tgJxVkwEFDvLxz2weTM5fbi7Zi7A-iv19Iq99zaKlPAcGuijT2WKrlJLZPeWmcXgJGKAnnQ6pVFe57iZ5M0FOkXTGXO1DTViqOpxh4MaJK1DrVSjU-yRLhykTXR90wjM6jaxYzDVYhLeiARq5-kXJZGSMLWKh-N1ueuTQV1KzjBH1-ownSy2O9Tc1MU1InG1EbRSqF8TPC6mjHWM4_fU53wTJ-oxAJ5RYL0ErMZKi8IFG3yScUf_gevBBQSZ9a3bHczuyoZaSTAQgo3D2EmyMY4HqX7ayhTkuYqCJTRXuFpBamsWs3YUa7a4LkSNS0OL6WBkkMHFSFtbsmt45D88FLHqI4KjIftpyhDERVYnb6ItmPUdvgts_f3WLcfdXsOAWXixIJjqE4tf9McrFUmafva-BoiP95Clrm-26WXLitvOtn-ZRCbPt3oVbAHY1G5O6Jn6fhbwUV8ABo5ZxmE9UOEsPKzWiEFcgBwlmmWjGebQiRayGI42DaQgJ59CekojJtHBWQn7qM2wZksOBTzXUX5eysWaDNqWUDNHyg3hqAJI8cKUIyEQzp2VMkmsVt1zdxXpXumx1zChju4K1k3EJAEpV7sU1HniVRMQhJHucum-ZBrJCciV_X54nMUB8cvRCUvS8olVfP4Kqz81GhBXbiK-9otV25wJ6RUbommfVXTNPAgXrNy1)
