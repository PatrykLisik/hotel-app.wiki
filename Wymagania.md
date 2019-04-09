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
1. Dodawanie i anulowanie rezerwacji
1. Modyfikowanie rezerwacji
1. Przeglądanie aktualnych rezerwacji i obłożenia pokoi
1. Przeglądanie historii rezerwacji
1. Dokonanie płatności
1. Wysłanie formularza kontaktowego
1. Wysłanie wiadomości e-mail potwierdzającej dokonanie rezerwacji

## Diagram przypadków użycia

![Diagram przypadków użycia](http://www.plantuml.com/plantuml/svg/bPG_Rjmw4CPxdMAmbRUmN_yGs0Ri0mG9KWSZQYoFI744YW8Z9cdI-0o6Z-4sdNVl5KacR7FZ3NQxrNpVR_vmXxpiFJe_jAOmTEF12pYkRprKx4Xv5blqccs73bleK6ciwRCV3S4iewqD5QYyEAXb-x2v0-n13RrFmPKsJDQlvh2HkgRgwwA--GsdFywVaSHWrRBbtZkSlbAiHOirfQ-vD7MgaTc5HV7I2QnknPE1G6NFdlx3hbjzBm2Uovp2IPGILOHEj3IqVaTP2ImfXjMalXU53sUJ-tOgB8uHog4QhHxMy3_GDq-s-XVLIMcurqo0se_1JWUc-32qbYgo7K5yGASO8Hr1ZhzEWqRgeSac77nuUdGHj5Wlax8RWTEpSpY12Ys1z59A8BZwzEKQvX9ibHagsaTHYsnoNtxMQOmmbank2JuzDg-zz_k06pRU3SqK13zsJC_gS1mPc8nU3ZlXjCFdRQK4AMdWpRsY1cBLREutTuUGBNc7szz75Qb4GmJH5W_1Z5HFZq7Z1UJkJ5YSr-XQ2GGMEsaEcligZj0Yb6Yqs8iZ21MniQmpf9YWxAvFTaUHN43LOFexbZLRl-CCAjBsmJ8rVIHuuMYzD-lGfDPcosuiBMi-m-xMOhVzXPkxvDtDa7btnNJBNIID4QIpq-giNwvd0Nj7d_hFdpHutOm-ZhtNd8qFVm4pyT6Xac1PZKlMnPM_fRDfBajx32cDjABUUjBZEujNPCUbTSwKucTnIROQMlC7)

## Wymagania niefunkcjonalne
1. System powinien być intuicyjny w użyciu, użytkownik po 15 minutach powinien wiedzieć jak korzystać ze wszystkich dostępnych funkcjonalności.
1. System powinien spełniać wymogi obowiązujących ustaw o ochronie danych osobowych.
1. Autoryzacja użytkownika w systemie wymaga podania hasła składającego się z minimum 8 znaków różnego rodzaju, wymagane jest, aby zawierało ono co najmniej jedną dużą literę oraz jeden znak specjalny.
1. System powinien być dostępny przez dowolną przeglądarkę internetową.
1. Aplikacja mobilna powinna być dostępna dla urządzeń z Androidem.
1. System powinien być dostępny w języku polskim.
1. System nie powinien być narażony na utratę danych w czasie awarii.

## Diagramy czynności

1. Rejestracja nowego użytkownika

![Diagram czynności](http://www.plantuml.com/plantuml/svg/ZP8nJZCn48LxdsBaAlcbNE4d4WXHHhH0CMITPBARcSXsPAqH3RVW7BHqa7jX9sGjfuYerfhtlhTFcfawZzRlDftQfYzv4WPzRzR6UOlpDG9BC4k1tVwpzwq4fXRrYnhz6yDayX_qhTZDhaCRmGuGQNNGPjBW6cX3t-zQqG96CzbQ3Dp38b7euP4Rv7w-kXg3NndEr8F7zkc4CiP0hXMj0Fx20vmdTB8apZWS4wvZ3rl9L88F8f3pJAbx6WHunaYcnC7bHDCvKrmfPN2jqEtVH0zYdWV_zM5Z9Gszxl8G8IwbuVh_TOURt9rCjGve9FVkTGNa3PL1QNgfRR5pGmjLFNyJ2dg-efFrO2oswWYE3gLUrJGzqzNz0000)

2. Pracownicy
![Diagram czynności](http://www.plantuml.com/plantuml/svg/ZLBDIiD04BxlKmmvDK8F-W1QGGHl1P62uc7SREsaczsIR0WRyU9RY8_XrPlslPmiMH9gIms1NPZlP-QRdLKEIrSNMcpu94VMG38lKTh6aFJ9YvYSf32TdaEoyDkFXfJJof02JPNpiEcHw-_F9X41TbVLXdxU9QcXYdtjSkrgrDIYp14oD5wke84dR4a517k9upv1wjgMHQsnR26ph4JurstXDshxnYByHxSnY9OmYHXh53I-m6Sq0QikKd0hPGHqmpyuN3z2Sili9ck3dcmzS6jypHNazVOh3Z9OW0NcaLprvec0y7M-Dprri04Oh8xstkELhjI8obYcNeKynkbpH5rlFj92qgTf534PBKMGuW84bUCD1DR_bZNQbSgyp6cVNeUxBmWD7bhLt7RnxwndI6pVsneaTfxPMHe7ZgaTzkv7VHKpljI5_WK0)

3. Pokoje
![Diagram czynności](http://www.plantuml.com/plantuml/svg/XLBDIiD04BxdAOQS6g47VG2j88AtWeZWps5CfdQsoMv8DeH4lFWMucDuzQPzBoT3bjPIQYvPTh-VcMzcLdkiV5FaKIb_zkmin7EtSeRYbsXobC1qUWhnRRV-Q9byJfO9Sgvz1wMWE8xq_QPkBF-yfqnwRPhn_dpb6yovnzGWP6YxT0ajF67Ff0WnY0w8gyQbguecnwg7p8a4unyBOPUqVhEivD4Y07W1a_3kBC63RRi2dr6FWgMp1FoIR0H3c_SULuyGNvSLjbclUcclfNn_6f2ovCOGc6RzjMa2z1kChaR0HXDWetkmq15BUKrRDC49xKAR3hbA1eDp5oYQuN4I16p6YqXbXcnKuR2nCluPmTO4AEjImxiY0-QkOBIuRm1pDmHg2RO33x7iMv50tzcKaoHq5gBPxpdsz1hDv22R_Gi0)

4. Rezerwacja pokoju 

![Diagram czynności 1](http://www.plantuml.com/plantuml/svg/VP1FIaCn4CRtSufXLYgyAzI25n0tWdyMiMzUEtrfKf898H4tGa_a4QptCWOLTD7L3CFl-_Y-MKOrGTFEmhvDKV4EwOOhXsnMMuDxF_jjecSukpZ7OLWWtPQdO9mmAeUTk8HPQj52038XNTM2yNZ0xArZV71TpvU4kc47Y8FbIOV5VJDuFEN5Dl8Ntb0rSqElG-MrFHx6pbk9Mdeu8S3VOEzluIVnl-leHwEppsMrmHG_NjFwcw0x4tfTdxlpNtbh3Un6cU05bcrfZ_e4)

5. Aktualne rezerwacje pokoi 

![Diagram czynności 1](http://www.plantuml.com/plantuml/svg/XP11JiCm44NtFiKegmOf2pX0QHVisLKgi9WcKpADOrkE8yj1xE0K78CZGE-57KLKAI0soTWpV_xxNdKEhUjRAKpyisEj85ithaUf22mDP3sM1ygUnE8YXw9OGhO9npVFv2Gf9f3SkN2Qv4nCGpkBiJ_hy1uMjteN70pOwEDBEMWLhdDmDIa1K4ZQks9vvx1vI1iYc-VHH1jMKGy98788aXsba-N7EYdYJ5JSLA4yuCpnbxiHRzioAeGO6bjozkFTpsG0a5WtncgFLQGag31-xbNt-Gf66ujUqOaSYc_iBHhkKlAa26LzldTCS9cdSafn7kD_Db8LxyMVuTQgbzh_UFtH-IeNOf8_YrMi-bP-0G00)

6. Wysłanie formularza kontaktowego
![Diagram czynności](http://www.plantuml.com/plantuml/svg/bP0nRlCm38LtdOBGakG7V8NyGI_GR1dI3cn29q9aqP1a27RHnKiFaUlKzoej6t2704KNsX8V7p-zNOZeOrDPLSlNHCCEzA4DGu_E49JigyQYxn1kx2BU8YUwi7vNwtyRA8ejwEUOs7SqgkicHEd-cD8gQ_PypdPIszDriPA3LigKiDvpxJ6DcjJMDFHEGBAU_cyWNiafWC9I6OljySdZJMGLNYQxoVNrLnH5Dj3e8nwoNmOEywvfX2t2AdeQxb-Va0oUkUBXVZ8hFIDQUjo75zTnY3ZqlE0lv3c3QUFZQ0rqM9kGhuKvmHjsXgRi9EVClRmVZgBx2poviodd-g5syjDKzXi0)


## Diagram komponentów

![Diagram komponentów](http://www.plantuml.com/plantuml/svg/POun3i8m54FtVmgh6qDx15JOc1ch3ARzGDeqL4bG18YxWm1L0ZPRzhDSnyIGpgEJYUt0WwBOQiWQmCdPWMrl2zm4QDQy4XtzfJqQb1kVDEorZmBC6ekoUTD6xYBDwZD1ZAUTTPv6NhcDo3aR-NAegYLc_9_zATJgk-Vj1m00)

## Diagram encji
![Diagram encji] (https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=diagram%20encji#R7Vxbd6o6EP41PnYvLt5eUWPLqooHqG2fXKlE5WwkHqSt3b%2F%2BJBgQBJVaqLBL%2ByCZDGQyGWa%2BGQI1sbva3jpwvRxiA1k1gTO2NbFXEwReaHDkh1I%2BdpSGKO4IC8c0GNOeoJl%2FECOy8xavpoE2EUYXY8s111HiDNs2mrkRGnQc%2FB5lm2MrOuoaLlCMoM2gFac%2Bmoa7ZFSe4%2FYdd8hcLNnQbX%2FCL3D2e%2BHgV5uNVxPEufe3615B%2F1qMf7OEBn4PkURQE7sOxu7uaLXtIovq1lfb7rz%2Bkd5AbgfZbpoTBGSIAppzAmzN62QeN3ybCeZ%2B%2BMpABtENa2LHXeIFtqEF9tTO0l1ZpJMnh2Rc5%2BOJNLhfDb%2F5TJukYcDNEhmM0YIvyOoE6upiCzuky8Y2veLGhY4r0ZUkNKCuoG0oXgeyjT2Z8Op4CG1iZZ05tt0%2BXJkWNbkJcgxoQ0Zm9sUT7XagZS5s0rDQnCioE9cXU%2BEGvzozdERJAjNJ6CyQe4SH6ZEqL3Rhtgq3CK8Q0QxhcJAFXfMtaniQ2e8i4NuvITlgy5hySQNbu3BJf9Sy8Xxx1m13zTdovSLfmzQtOn3DfIusZ%2FO%2FV%2BowOi94e7Mx%2F5j2oiZK1Bthx0DODSGThqc27n3nzmiv580aQU%2FYddFu4rpQnf4HHGtoGMG1hfV2PzA5WtDfBw2oU1UZAF9SMmlP2F23T3XhC5E8aQbHxaMWQSeHWC9ahYfnZkSZgXyhCwoxrs0azg65uPhUAllfMIlih0QnRjF8yvg%2BNPk9Oc4o904yUmJ8mBMD9%2B%2F5lCN7y5T98ELK4amBZD68T3mJ8ZyR5pMnVoJlIhglJt1ZlL7zDj79IHS9Icc1CVKTWERw8ToeHzDhmlteuJmb1OOG45nn47yARl1LgMBoY4ZX5owdn4t0Dv6NfCLxlZz3F%2FT4sJEOSEUIcTJAmDr20XbSQEeDIFUR2p6MXqy33mTYgOF0sd3Ytd9DqLfNeJZhwMvlEfCEL2LPrek%2BsdWjxx7u%2FNUKcOhTGKM%2BBxi1gPiGSt%2FbhqbS%2B2CNy5BPOwXyEbMGPt6pRCvwI8SwxqbtbkJXHlPC3iJFLmqRzfpBAnOOX2wc2OBOgr1FBlNJZaSP%2Btu0%2Ffj2YPP6BkvLCZLh3Q1%2FiaHuqQNMfZZnbv8i1%2F1ghgBfXXzEoJkRM5vmT1pIEc05SAqjd9%2F%2B1txPxWt9zdrFNDhfyMXcY%2FZZF6P22RYa0UvspGRnHTjPz5nqMT2UKYFQAYGmE0mXlVGVQpxHYtdLIboDGYz0ayYRoAvG1E5kLSxGXmC5fy9ejJdVRRlmJGJ62By5Tb5oj%2BQXrijMtl82691tkIoUa6fMLiKnabqk6tOepINEBUZ4wah3nLPKUEqYofAH%2BK7hV9rPZSh8K48UpVm%2BkNpVRrrU1ad9RR1WMfUHxtSUo%2BvgSc9n4E8HTI2qoSc95x3U00ekKnaUMHa06gexo56yusXzGcSO5MrBJc%2FiLqkc%2BBn3DfeL44RaJO1ucq3a6bzba42RY5JZI6e4hYX8qmHNaz0GTDYb%2FpvMJig4lbrelJ9ZZF82uhiKtssHRelzR63CoOcRR2Eejg6UW3mUjyxnRh5LmvaoqL3pnaTdFUQbKriVNV31ypOZ1Rky0FVfVjV9OpKGCQINpIOuXIpNF5WHODCU5EGiDi%2B7ntRTgaYlXbCC2d%2F3ELkhpC3RNPMo0fhYqUyBsdoyVbK4eLBg31%2BLqCrbf5vbFFop3WY%2BXlMon9dUxvKoelBc8KJ26In%2BtSrbOdfVPx08wpX2wm3uZLX378ttqu2nVQhkIbDVTJs5iLkV6C95%2F6mqtJ6stCYqup6i2pr5ltQvmUa9fAiJ7jyq4NH5kFIYaOBtFRs9DDtAvQpU6g8URc1VgE%2BrZAyU8QAUSyb9eVxcfOTZkKQCqdgSdhUtdxScPk0B%2FzzI4yHBvoVVWiVYJdgBscpgrp3BBDuF%2FBfoxLQZTBZv0CVnMK3iZjCnvg5xaj%2FSX5X5NOKZz6l8oyDZT6Oc2c80FtirPOg4Y2HyoA7oXTMN0oE0VhKgoD6J0zrSoKuMEvYq91W5d5uQJvRVAKYdMAGqdAu0z8%2BvivxFjPx8%2Feq1yxK%2BnCKPJorcrfY%2BlMk3Z5G9ZOCjmelEnlVdWTO%2BSBNp8FDc%2BtBYeqZ4aDoE%2Bp3SK6yYWQhWhcoihMqDTyDwHHf1UCmI10ySg7z4XJIsimItlCYHb%2Fb8hNd2kteNK91jQ6Fe1WNKZ1On8HVR7IorH9yPbAaroP%2FP3r2X%2FlsvPq7%2BcSlQJViF5guO5tup3%2Fa5AMyT5v5b6F5f6IPzIvgf)