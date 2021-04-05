### Javascript

* Ik gebruik `const` en `let`, `var laat ik achterwege`
* Code eindigt altijd met `;`
* Ik maak gebruik van camelCase
* Ik maak gebruik van `es6` syntax.

### CSS

* Alle comments worden boven de code geplaatst met /* comment */
* Classes worden gebruikt waar nodig. 

### EJS

* Voor deze feature maak ik gebruik van EJS templating en alle files staan in de map views
* Partials worden aangemaakt en gebruikt voor gemakkelijk en dynamische header, head en footer.
* Alle overige bestanden staan in de map views met een duidelijke titel van de pagina.

### Formatters

Als formatter maak ik gebruik van de beautify extensie binnen VSCode. Hiermee worden slordigheden aangepast en zoals de naam het al zegt, wordt de code fraaier gemaakt.

### Linter

Als linter gebruik ik de NPM package: ESlinter. Ik gebruik deze omdat je gemakkelijk de rules kunt invoeren en veranderen waar nodig. Alle rules staan op een rijtje beschreven op de documentatiepagina van [ESLint](https://eslint.org/docs/rules/).

De rules die ik heb toegevoegd om mijn code op fouten te bekijken zijn: 
        "semi": ["error", "always"],

        "quotes": ["error", "double"],

        "camelcase": ["error", { "properties": "always" }],

        "block-spacing": ["error", "always"],

        "comma-spacing": ["error", { "before": false, "after": true }],

        "no-mixed-spaces-and-tabs": ["error", "smart-tabs"]
    }