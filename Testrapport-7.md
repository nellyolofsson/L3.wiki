 Användaren ska kunna se de senaste 30 dagarna i en graf #7 

### Test #7

 1. Starta applikationen skriv npm run dev i terminalen
 2. Tryck på länken ex: http://localhost:3000/ i terminalen
 3. Klicka på "elpriser senaste 30 dagarna"
 4. Välj region
 5. Kontrollera att de senaste 30 dagarna visas i en graf för vald region


| Testfall | Indata                                                                   | Förväntat resultat             |
| -------- | -------------------------------------------------------------------------- | ------------------------------ |
| 1        | Starta applikationen, öppna webbläsaren och gå till http://localhost:5000/ | Appen laddas korrekt           |
| 2        | Klicka på "elpriser just nu" i appen                                       | Elpriser-sidan öppnas korrekt. |
| 3        | Välj en region                                                             |   Vald region markeras korrekt.  
| 4         |Kontrollera att elpriser visas på sidan                                    | En graf med elpriser visas för vald region. |
