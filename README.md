# Ticket Price Calculator

## Ändringar

Detta har ändrats i koden i filen "price_calculator.py":

- age <= 13 har ändrats till age < 13.
- return 80 har ändrats till if age >= 65: return 80 samt att jag har justerats så att return-satsen ligger inuti det tillhörande if-villkoret. 

Detta har ändrats i koden i filen "test_price_calculator.py":

- Gränsvärden (12, 50), (13, 100) och (64, 100) har lagts till. 


## Testresultat och analys

Testerna visar att den nya koden har ändrat prisregeln för personer som är exakt 13 år. 
I den tidigare koden betalade de 50 kr, medan de i den nya koden betalar 100 kr. Testerna passerar eftersom det förväntade resultatet har ändrats.