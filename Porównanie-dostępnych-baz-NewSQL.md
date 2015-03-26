## Ewolucja Systemów zarządzania bazami danych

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
* NuoDB ([Home](http://www.nuodb.com/explore/newsql-cloud-database-product)) - jest to rozproszona relacyjna baza danych. Silink bazy danych został napisany od podstaw z rozproszonym przetwarzaniem na uwadze. 
Kluczowe asepekty: Elatyczna modularna topologia, zautomatyzowana administracja, transakcyjność, interfejs SQL.  

* Infinitum ([Home](http://infinitumdb.com/)) - Silnik bazy danych wykorzystujący technikę horizontal-scale dla rozproszenia bazy na wielu serwerach i równoważnia obciążenia. Działą w architekturze w pełni rozproszonej - każdy serwer może pełnić funkcje master. Brak punktu centralnego podnosi dostępność bazy.  Produkt oferuje automatyczne przekierowanie ruchu w przypadku awarii serwera. Umożliwia tworzenie procedur/trigerrów w Javie oraz Scali w tym procedur uruchamianych w trybie map-reduce.

* TokuDB([Home](http://www.tokutek.com/tokudb-for-mysql/) ) - storage backend dla MySQL. główną zaletą jest pełna kompatybilność z interfejsami MySQL, można bezboleśnie prze-konwertować istniejące bazy danych MySQL na silnik toku zyskując znaczny przyrost wydajność. Kluczem do znacznej poprawy wydajności jest zastąpienie drzew B+ w reprezentacji danych własną strukturą tzw Fraktalne Drzewa Indeksowe. Oferuje szybkie wstawianie danych dzięki drzewom fraktalnym, co pozwala niwelować lagi na serwerach podrzędnych podczas replikacji. Baza danych oparta o ten silnik świetnie się skaluje, zjawisko starzenia się bazy jest znacznie ograniczone przez brak konieczności przebudowy indeksów. Oferuje również solidną kompresję danych. Niestety nie jest obecnie wspierany przez MySQL Cluster ani MariaDB Cluster przez co jego gotowość do pracy w środowisku rozproszonym jest ograniczona do tradycyjnej replikacji master-slave