# Gaminančio vartotojo planų skaičiuoklė

Paprasta naršyklinė skaičiuoklė, kuri pagal įvestus:
- elektrinės galią (kW),
- suvartojimą (kWh),
- pagaminimą (kWh),
- persiuntimo tarifą (Eur/kWh),

paskaičiuoja skirtumus tarp atsiskaitymo planų pagal **žemosios įtampos** reikšmes.

## Naudotos formulės (žemoji įtampa)

1. **Atsiskaitymas už atgautą energijos kiekį**
   - `atgauta_kWh × 0.0726`
2. **Atsiskaitymas už leistiną generuoti galią**
   - `kW × 5.0336` (mėnesiui)
3. **Atsiskaitymas kilovatvalandėmis pagal procentus**
   - operatoriui: `pagaminimas × 37%`
   - vartotojui lieka: `pagaminimas × 63%`
   - EUR palyginimo ekvivalentas: `max(suvartojimas − (pagaminimas × 63%), 0) × persiuntimo tarifas`
4. **Atsiskaitymas pagal persiuntimo paslaugos tarifą**
   - `atgauta_kWh × persiuntimo_tarifas`

## Paleidimas

Atidarykite `index.html` naršyklėje.
