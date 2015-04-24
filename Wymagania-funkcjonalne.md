# Opis wymagań
1. System posiada możliwość ładowania danych z zewnętrznego źródła. W naszym przypadku jest to zbiór Tweet-ów.
2. Ładowanie danych do systemu odbywa się za pomocą Spark Streaming.
3. Dzięki modułowi Frontend (opisanego na stronie Architektura) mamy możliwość wykonywania zapytań SQL-owych zarówno na bazie danych jak i na Sparku (za pomocą Spark SQL).
4. Możliwe skalowanie bazy danych (TokuDB) za pomocą replikacji.

