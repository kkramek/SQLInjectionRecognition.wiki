Repozytorim zawiera dwa pliki wykonywalne:

1. **Testing.exe** - Umożliwia szybkie sprawdzenie gotowych modeli. (Pomija etap uczenia)
                 Po uruchomieniu pobiera on z folderu Data pliki model.model oraz vocabulary.txt potrzebne do klasyfikacji.

2. **Learning.exe** - Umożliwia tworzenie nowych modeli i późniejsze ich sprawdzenie.
                  Uruchomienie powoduje załadowanie zestawów danych z folderu Data 
                  (NegativeDataSet.txt oraz PositiveDataSet.txt). Następnie na ich podstawie tworzony jest słownik oraz 
                  model.
*                   model_{dokładność}_accuracy.model
*                   vocabulary_{dokładność}_accuracy.txt