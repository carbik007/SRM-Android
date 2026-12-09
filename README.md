# SRM Knives pro Android

Aplikace pro e-shop [srmknives.cz](https://srmknives.cz), vycházející ze zdrojového tagu [Zlepšovák.cz v1.3.14](https://github.com/carbik007/Zlepsovak-Android/tree/v1.3.14). První verze SRM je 1.0.0 (versionCode 1), identifikátor aplikace je `cz.srmknives.webapp`.

Obsahuje WebView, oblíbené položky, skenování EAN, sdílení, obnovování gestem, stahování a nastavení. Menu je dostupné v češtině, slovenštině, polštině, němčině a angličtině.

## Sestavení

Otevřete projekt v Android Studiu s JDK 17 a Android SDK 36. Na Linuxu nebo macOS spusťte `./gradlew :app:lintDebug :app:assembleDebug`, na Windows `gradlew.bat :app:lintDebug :app:assembleDebug`. Debug APK najdete v `app/build/outputs/apk/debug/` nebo v artefaktu `SRMKnives-debug` ve workflow Android APK.

## Vydávání

1. V nastavení repozitáře přidejte Actions secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` a `KEY_PASSWORD` pro podpisový klíč SRM. Pro všechny distribuované verze SRM používejte stejný klíč.
2. Po úspěšném běhu Android APK označte commit tagem odpovídajícím `versionName`, pro první vydání `v1.0.0`.
3. Workflow sestaví a podepíše release APK, ověří verzi a vytvoří vydání se souborem `SRMKnives.apk`.

Aplikace za běžného nastavení zkontroluje při spuštění nejnovější veřejné vydání v tomto repozitáři. Ruční kontrola je v menu. Při novější verzi nabídne stažení a instalaci potvrdí uživatel v Androidu.

Workflow Gradle dependency graph přikládá sestavovací a běhové závislosti a dostupný GitHub SBOM. Dependabot kontroluje Gradle a GitHub Actions každý týden.
