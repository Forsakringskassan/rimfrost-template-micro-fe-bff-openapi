# OpenAPI-specifikation för template micro-fe BFF

Mall för en `<namn>-bff-openapi`, alltså specen för API:t mellan en mikrofrontend och dess BFF.
Den här specen beskriver API:t mellan `rimfrost-template-micro-fe` och `rimfrost-template-micro-fe-bff`.

- BFF:en implementerar det genererade interfacet `TemplateBffControllerApi` från `rimfrost-template-micro-fe-bff-openapi-jaxrs-spec` (Maven).
- FE:n genererar TypeScript-typer med `openapi-typescript` från `openapi.yaml` på en release-tagg.

## Skapa en ny bff-openapi från mallen

1. Skapa repot `rimfrost-<namn>-bff-openapi` i Forsakringskassan, som kopia av det här repot.
2. Byt namn på de två underkatalogerna till `rimfrost-<namn>-bff-openapi-jaxrs-spec` och `rimfrost-<namn>-bff-openapi-spec`, och byt samma namn i `settings.gradle` och `build.gradle`.
3. Sätt `description` och `group` i `gradle.properties` (t.ex. `se.fk.rimfrost.regel.<namn>.bff`) och låt `version=0.0.0` stå kvar. Release-workflowet sätter versionen.
4. Skriv om `openapi.yaml`: titel, beskrivning, taggen (den ger interfacets namn, `<Tagg>Api`) och modellerna.
5. Släpp den första versionen genom att köra workflowet **Bundle API Release** (`gradle-release.yaml`) från main. Det publicerar `-jaxrs-spec`-artefakten i GitHub Packages och sätter en tagg som FE:n kan peka på.

Genererade Java-klasser hamnar i paketet `<group>.jaxrsspec.controllers.generatedsource` (interfacet) och `...generatedsource.model` (modellerna). `generateRootResources=false` gör att ingen `RestApplication` genereras, eftersom Quarkus annars plockar upp den.

## Bygga lokalt

```bash
./gradlew build publishToMavenLocal
```

Kräver `PACKAGES_RW_ACTOR` och `PACKAGES_RW_TOKEN` (en token med `read:packages`) för att hämta `se.fk.gradle:gradle-conventions` och paketlistan från GitHub Packages, t.ex. `PACKAGES_RW_ACTOR=$(gh api user -q .login) PACKAGES_RW_TOKEN=$(gh auth token) ./gradlew build publishToMavenLocal`.
