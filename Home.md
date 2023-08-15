Welcome to the noter wiki!

//`````` konvertere til det valgte sprog
```csharp
//kommentar
        public Calculation(Parameters parameters, decimal antalkm, decimal antalmin)
        {
            //start + kilometert * kilometer + min * min + extra

            Parameters = parameters;
            Antalkm = antalkm;
            Antalmin = antalmin;
        }

     public decimal Getprice()
        {
            return Parameters.startingprices + Parameters.priceprkm * Antalkm + Parameters.priceprmin * Antalmin;
        }
```