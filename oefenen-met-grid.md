#oefenen me grid
voor deze css oefening heb ik gebruik gemaakt van grid, hiermee kan je makkelijk structuur geven aan je site en overzichtelijk werken.
met grid gebruik je de volgende css lines:
* `grid-template-columns`
* `grid-template-rows`
* `grid-template-areas`
* `grid-area`
### grid-template-columns
grid-template-columns zorgt voor de breedte van de grid stukjes, voorbeeld:
`grid-template-columns: 1fr 2fr 1fr;`
![image](https://github.com/Seijno/layout-in-css/assets/104066080/ad925909-655b-4f85-a35c-45e6883ce726)

### grid-template-rows
grid-template-rows zorgt voor de hoogte van de grid stukken met als voorbeeld:
`grid-template-rows: 1fr 4fr;`
![image](https://github.com/Seijno/layout-in-css/assets/104066080/dfede543-8f27-434e-8be5-bc72a1b13d97)

### grid-template-areas
grid-template-areas geeft de vorm van de indeling waardoor je kan zorgen dat bijvoorbeeld de header op de goede plek komt:
`grid-template-areas: 
          "h h f"
          "n m f";`
(psst meer over de letters hieronder)

### grid-area
grid-area maakt van selectors de letters die ik hierboven heb gebruikt:
`header{
        grid-area: h;
      }`