# Awenta HRV dla Home Assistant

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz)
[![GitHub Release](https://img.shields.io/github/v/release/goliat931/Awenta_AHR_for_Home_Assistant)](https://github.com/goliat931/Awenta_AHR_for_Home_Assistant/releases)

Nieoficjalna integracja rekuperatorów **Awenta** (np. Awenta AHR / Awenta PRO) sterowanych przez chmurę Awenta, czyli to samo konto, którego używasz w aplikacji mobilnej Awenta.

Zmiany stanu docierają do Home Assistant od razu przez WebSocket, bez odpytywania.

🇬🇧 [English documentation](README.md)

## Funkcje

| Platforma | Encja | Opis |
| --- | --- | --- |
| `fan` | *nazwa urządzenia* | Włączanie/wyłączanie i 3 biegi (33 % / 66 % / 100 %). Zapamiętuje ostatni bieg. |
| `select` | Tryb pracy | `Recuperation` (odzysk ciepła), `Supply` (nawiew), `Extract` (wywiew). |
| `sensor` | Temperatura | Temperatura mierzona przez urządzenie (°C). |
| `sensor` | Wilgotność | Wilgotność względna (%). |
| `sensor` | Czas do wymiany filtra | Godziny do wymiany filtra, ta sama wartość co w aplikacji Awenta (np. `2160 h` = 90 dni). Atrybut `days_left`. |
| `binary_sensor` | Wymiana filtra | Włącza się (problem), gdy licznik filtra spadnie do 0, czyli wtedy, gdy rekuperator zaczyna mrugać na czerwono. |

Dodatkowo:

- Gdy połączenie z urządzeniem zostanie zerwane, encje są *niedostępne* zamiast pokazywać stare wartości.
- Po zmianie hasła Home Assistant poprosi o ponowne zalogowanie.
- Tłumaczenia: polski i angielski.
- Każdy rekuperator z konta jest osobnym urządzeniem.

## Wymagania

- Home Assistant **2024.11** lub nowszy.
- Konto Awenta z rekuperatorem dodanym w aplikacji mobilnej.
- Dostęp z Home Assistant do `ahr.awenta.pl` (porty 443 i 31990).

## Instalacja

### HACS (zalecane)

[![Otwórz repozytorium w HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=goliat931&repository=Awenta_AHR_for_Home_Assistant&category=integration)

1. Kliknij przycisk powyżej **albo** w Home Assistant otwórz **HACS → ⋮ (prawy górny róg) → Niestandardowe repozytoria** i dodaj  
   `https://github.com/goliat931/Awenta_AHR_for_Home_Assistant` z typem **Integracja**.
2. Wyszukaj **Awenta HRV** w HACS i kliknij **Pobierz**.
3. Zrestartuj Home Assistant.

O nowych wersjach HACS powiadomi w **Ustawienia → Aktualizacje**.

### Ręcznie

1. Pobierz `awenta_ahr.zip` z [najnowszego wydania](https://github.com/goliat931/Awenta_AHR_for_Home_Assistant/releases).
2. Rozpakuj do `<config>/custom_components/awenta_ahr/`.
3. Zrestartuj Home Assistant.

## Konfiguracja

[![Dodaj integrację](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=awenta_ahr)

1. **Ustawienia → Urządzenia oraz usługi → Dodaj integrację**, wyszukaj **Awenta HRV** (albo kliknij przycisk powyżej).
2. Podaj **e-mail** i **hasło** z aplikacji Awenta.
3. Wszystkie rekuperatory przypisane do konta zostaną dodane automatycznie.

Całość konfiguruje się w interfejsie, bez YAML.

## Przykładowa automatyzacja

Powiadomienie o konieczności wymiany filtra:

```yaml
automation:
  - alias: "Rekuperator – wymień filtr"
    triggers:
      - trigger: state
        entity_id: binary_sensor.rekuperator_wymiana_filtra
        to: "on"
    actions:
      - action: notify.notify
        data:
          message: "Czas wymienić filtr w rekuperatorze Awenta."
```

Zamień `binary_sensor.rekuperator_wymiana_filtra` na ID swojej encji.

> **Uwaga:** licznik filtra po wymianie kasuje się na urządzeniu albo w aplikacji Awenta. Komenda resetu nie jest znana z API, więc integracja jej nie wysyła.

## Rozwiązywanie problemów

Włącz logi debug w `configuration.yaml`, zrestartuj HA i odtwórz problem:

```yaml
logger:
  default: warning
  logs:
    custom_components.awenta_ahr: debug
```

Log dołącz do [zgłoszenia na GitHubie](https://github.com/goliat931/Awenta_AHR_for_Home_Assistant/issues).

Można też użyć **Ustawienia → Urządzenia oraz usługi → Awenta HRV → ⋮ → Włącz logowanie debugowania**.

## Usuwanie

1. **Ustawienia → Urządzenia oraz usługi → Awenta HRV → ⋮ → Usuń**.
2. Jeśli instalowano przez HACS: **HACS → Awenta HRV → ⋮ → Usuń**, potem restart Home Assistant.

## Zastrzeżenie

Integracja jest nieoficjalna i nie jest powiązana z firmą Awenta. Korzysta z tego samego API chmurowego co aplikacja mobilna, które może się zmienić bez uprzedzenia. Nazwa i logo Awenta należą do ich właściciela.

## Autorzy

Autorem oryginalnego projektu jest **MateiiK**. Jeśli integracja Ci się przydaje, możesz [postawić mu kawę](https://www.buymeacoffee.com/MateiK).

Notatki techniczne o API: [WEBSOCKET_API.md](WEBSOCKET_API.md).

## Licencja

[MIT](LICENSE)
