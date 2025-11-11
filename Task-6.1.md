# Task 6.1

## Requisitos: 
1) Duplicar todas as classes que configuram e definem o desbloqueio por padrão e a entrada do padrão no enum `ScreenLockType`.
2) Investique a classe `DevicePolicyManager` e crie um quality para o desbloqueio devtitans.
3) Faça as alterações necessárias para conseguir compilar a alteração.


## Arquivos modificados: 

No arquivo `ChooseLockGeneric.java` em `/aosp/packages/apps/Settings/src/com/android/settings/password`

```c
ScreenLockType lock = ScreenLockType.fromKey(unlockMethod);
            if (lock != null) {
                switch (lock) {
                    case NONE:
                    case SWIPE:
                    case PATTERN:
                    case DEVTITANS:
                    case PIN:
                    case PASSWORD:
                    case MANAGED:
                        updateUnlockMethodAndFinish(
                                lock.defaultQuality,
                                lock == ScreenLockType.NONE,
                                false /* chooseLockSkipped */);
                        return true;
                }
            }
```
- Incluído no switch o case DEVTITANS.

No arquivo `ScreenLockType.java` em `/aosp/packages/apps/Settings/src/com/android/settings/password` novamente.

```c
public enum ScreenLockType {

    NONE(
            DevicePolicyManager.PASSWORD_QUALITY_UNSPECIFIED,
            "unlock_set_off"),
    SWIPE(
            DevicePolicyManager.PASSWORD_QUALITY_UNSPECIFIED,
            "unlock_set_none"),
    PATTERN(
            DevicePolicyManager.PASSWORD_QUALITY_SOMETHING,
            "unlock_set_pattern"),
    DEVTITANS(
            DevicePolicyManager.PASSWORD_QUALITY_DEVTITANS,
            "unlock_set_devtitans"),
    PIN(
            DevicePolicyManager.PASSWORD_QUALITY_NUMERIC,
            DevicePolicyManager.PASSWORD_QUALITY_NUMERIC_COMPLEX,
            "unlock_set_pin"),
    PASSWORD(
            DevicePolicyManager.PASSWORD_QUALITY_ALPHABETIC,
            DevicePolicyManager.PASSWORD_QUALITY_COMPLEX,
            "unlock_set_password"),
    MANAGED(
            DevicePolicyManager.PASSWORD_QUALITY_MANAGED,
            "unlock_set_managed");

```
- Incluído mais um método de desbloqueio chamando DEVTITANS e entregando um novo quality denominado `PASSWORD_QUALITY_DEVTITANS`.

Ainda no mesmo arquivo ainda é preciso modificar a class `ScreenLockType fromQuality`:
```c
 public static ScreenLockType fromQuality(int quality) {
        switch (quality) {
            case DevicePolicyManager.PASSWORD_QUALITY_SOMETHING:
                return ScreenLockType.PATTERN;
            /*====Modificando para devtitans====================*/
            case DevicePolicyManager.PASSWORD_QUALITY_DEVTITANS:
                return ScreenLockType.DEVTITANS;
            /*================================================= */
            case DevicePolicyManager.PASSWORD_QUALITY_NUMERIC:
            case DevicePolicyManager.PASSWORD_QUALITY_NUMERIC_COMPLEX:
                return ScreenLockType.PIN;
            case DevicePolicyManager.PASSWORD_QUALITY_ALPHABETIC:
            case DevicePolicyManager.PASSWORD_QUALITY_ALPHANUMERIC:
            case DevicePolicyManager.PASSWORD_QUALITY_COMPLEX:
                return ScreenLockType.PASSWORD;
            case DevicePolicyManager.PASSWORD_QUALITY_MANAGED:
                return ScreenLockType.MANAGED;
            case DevicePolicyManager.PASSWORD_QUALITY_UNSPECIFIED:
                return ScreenLockType.SWIPE;
        }
        return null;
    }
```
E por ultimo no arquivo `DevicePolicyManager.java` em `/aosp/frameworks/base/core/java/android/app/admin`

```c
    public static final int PASSWORD_QUALITY_DEVTITANS = 0x10001;
```
- Criado um novo valor para o quality DEVTITANS.



