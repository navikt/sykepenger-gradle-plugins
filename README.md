# sykepenger-gradle-plugins

Felles Gradle-plugins for byggene i team SAS (tbd). De gir alle prosjektene samme oppsett for Kotlin, tester, formatering, sikkerhetsfikser i avhengigheter og bygging av container-image.

## Plugins

| Plugin | Brukes i | Hva den gir |
|---|---|---|
| `no.nav.sykepenger.root` | Rotprosjektet | Det samme som `module` |
| `no.nav.sykepenger.module` | Alle moduler | Formatering med ktlint. `check` formaterer koden, og lokalt legges det inn en git-hook som formaterer før commit. |
| `no.nav.sykepenger.kotlin` | Biblioteker og apper | Det samme som `module`, pluss Kotlin og JVM 25, JUnit 5, felles BOM-er for blant annet Ktor, Jackson og Micrometer, og versjonskrav som tvinger fram versjoner uten kjente sårbarheter. |
| `no.nav.sykepenger.deployable` | Apper | Det samme som `kotlin`, pluss bygging av container-image med Jib på Navs Java 25-image. |

En app setter `mainClass` og eventuelt `imageName` i en `sykepengerDeployable`-blokk:

```kotlin
plugins {
    id("no.nav.sykepenger.deployable")
}

sykepengerDeployable {
    mainClass = "no.nav.helse.minapp.AppKt"
    imageName = "helse-minapp" // valgfri, standard er navnet på rotprosjektet
}
```

## Hvem bruker dem

De fleste Kotlin-repoene i team SAS, for eksempel Spleis, Spesialist, Sparkel og Spre. Prosjektene angir versjonen i `gradle/libs.versions.toml` og henter pluginene fra GitHub Packages. I CI går det via `navikt/maven-release`, og lokalt via Navs mirror `github-package-registry-mirror.gc.nav.no`, som ikke krever token.

## Versjoner av avhengigheter

Versjonene pluginene bruker, står i `gradle/libs.versions.toml`. Bygget lager et konstantobjekt fra katalogen, slik at Dependabot kan holde versjonene oppdatert på ett sted.

## Bygg og publisering

Hver push til `main` bygger og publiserer en ny versjon til GitHub Packages. Versjonsnummeret er tidspunktet for bygget, på formen `ÅÅÅÅMMDD.TTMM`.
