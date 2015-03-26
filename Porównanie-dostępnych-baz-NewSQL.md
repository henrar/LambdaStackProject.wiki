## Ewolucja Sytemów zarządzania bazami danych

Relacyjne systemy zarządzania bazami danych stały się podstawową metodą przetwarzania dużych zbiorów danych Główną charakterystyką kojarzoną z tymi systemami jest zachowywanie właściwości **A**tomicity **C**onsistency **I**ntegrity **D**urrability podczas przetwarzania transakcji.  Siłą SQL-owych baz danych jest połączenie definicji danych, manipulacji, oraz odpytywania.

 Oferowanie tak szerokiego wachlarza funkcjonalności powoduje trudności z utrzymaniem wysokiej wydajności takich systemów. Skupienie się tych systemów na dbałości o integralność danych uniemożliwa tym systemom nadążanie za potrzebami współczesnego świata. Systemy RSZDB są wstanie zaoferowań wydajność rzędu 1000 transakcji na sekundę. Kilka lat temu taka wydajność była wystarczającą.  Dzisiejsze systemy w szczególności w zakresie systemów OLTP takich jak chodziarz kampanie reklamowe w czasie rzeczywistym, gry multiplayer czy też analiza ryzyka  wymagają wydajności nie w tysiącach ale w milionach transakcji na sekundę.

W odpowiedzi na te problemy powstał nowy gatunek systemów zarządzania tzn bazy NoSQL.  Systemy te rezygnują z relacyjnego modelu przechowywania danych. Do popularnych alternatyw należą:
* Document-oriented model - Model orientowany dokumentami. Jest to model przechowywania słabo strukturyzowanych danych
* Graph Database - przechowywanie danych w formie grafu
* Bazy Assocjacyjnie - Dane przechowywane są w postaci klucz wartość w tabelach asocjacyjnych
Głównym celem odejścia od modelu relacyjnego jest zwiększenie elastyczności przechowywania danych w bazie co powala poprawić wydajność systemu. Bazy NoSQL najczęscij odchodzą od gwarantowania własności ACID na rzecz zwiększonej przepustowości. Systemy te najczęściej znajdują zastosowanie w aplikacjach klasy Big Data oraz w aplikacjach webowych czasu rzeczywistego.

Ostatnio jednak na scenie zarządzania bazami danych pojawiało się nowe rozwiązanie mające u swoich podstaw założenie połączenia świata baz SQL z wydajnością i skalowalnością systemów NoSQL.

## NewSQL

Jest to nowa klasa Systemów Zarządzania Relacyjnymi Bazami Danych dostarczająca wydajności i skalowalności niezbędnej w systemach klasy OLTP. Systemy te zamiast rezygnować z gwarancji oferowancyh przez istniejące systemy, proponują rozwiązanie problemu wydajnosci bazy danych poprzez lepsze wykorzystanie coraz bardziej dostępnej pamięci ram jak również przeniesienie silnika bazy danych oraz danych do środowiska rozproszonego.
Wykorzostanie tehcnologii takich jako shared nothing clutering, in memory storage pozwala znacznie poprawić wyjdaność tych systemów. 

Przedstawicielami tej nowej technologi posidającymi darmowe wersje są następujące rozwiązania:
* NuoDB ([Home](http://www.nuodb.com/explore/newsql-cloud-database-product))
* Infinitum ([Home](http://infinitumdb.com/))
* MySQL Cluster( with TokuDB [Home](http://www.tokutek.com/tokudb-for-mysql/) )
* MariaDB 