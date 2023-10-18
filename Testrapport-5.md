 Användaren ska kunna välja elpriser för olika regioner #5 

### Test #5

 1. Starta applikationen skriv npm run dev i terminalen
 2. Tryck på länken ex: http://localhost:5000/ i terminalen
 2. Klicka på "elpriser just nu"
 3. Välj en region
 4. Kontrollera att elpriser visas för vald region
 5. Välj en ny region
 6. Kontrollera att elpriser visas för vald region

| Testfall | Indata                                                                   | Förväntat resultat             |
| -------- | -------------------------------------------------------------------------- | ------------------------------ |
| 1        | Starta applikationen, öppna webbläsaren och gå till http://localhost:5000/ | Appen laddas korrekt           |
| 2        | Klicka på "elpriser just nu" i appen                                       | Elpriser-sidan öppnas korrekt. |
| 3        | Välj en region                                                             |   Vald region markeras korrekt.  
| 4         |Kontrollera att elpriser visas på sidan                                    | En tabell/graf med elpriser visas för vald region. |
| 5        | Välj en ny region | Vald region markeras korrekt.|
| 6 | Kontrollera att elpriser visas på sidan | En tabell/graf med elpriser visas för vald region. |