## Instalowanie zależności i uruchamianie projektu

```bash
$ node -v
v16.15.0
$ git clone git@github.com:glipecki/cebulendarz.git && cd cebulendarz
$ yarn
$ yarn global add firebase-tools
$ firebase login
$ cp .env.template .env && nano .env
$ yarn start
```

## Konfiguracja IntelliJ

### Prettier

Konfiguracja formatowania kodu jest zapisana w .prettierrc.
IntelliJ może automatycznie stosować formatowanie zgodne z prettier w ramach standardowej akcji 'refromat code', w tym celu należy:
- File | Settings | Languages & Frameworks | JavaScript | Prettier -> Zaznaczyć opcję: On 'Reformat Code' action ([settings page](jetbrains://WebStorm/settings?name=Languages+%26+Frameworks--JavaScript--Prettier))
- Dodatkowo, warto dodać html i json do rozszerzeń w "Run for files" (standardowo format:check weryfikuje też te pliki)

### ESlint

Konfiguracja analizy kodu jest zapisana w .eslintrc.json.
IntelliJ może automatycznie stosować reguł zgodne z eslint w ramach statyczne j analizy kodu.
Gdyby reguł nie były automatycznie wykryte możliwe jest zastosowanie ręcznej konfiguracji zgodnie z:
- File | Settings | Languages & Frameworks | JavaScript | Code Quality Tools | ESLint ([settings page](jetbrains://WebStorm/settings?name=Languages+%26+Frameworks--JavaScript--Code+Quality+Tools--ESLint))
- Manual ESLint configuration
  - Working directories ustawić na root projektu
  - ESLint package ustawić na `root projektu\node_modules\eslint`
- Configuration File zostawić na "Automatic search"