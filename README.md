# Analiza Logów - n8n Workflow

Automatyczny workflow do zbierania i analizy logów z wielu serwerów przy użyciu AI (Claude CLI).

## Opis

Workflow zbiera logi z różnych źródeł infrastruktury, centralizuje je na jednym serwerze, a następnie wykorzystuje agenta AI do automatycznej analizy i generowania raportu o błędach i problemach.

## Architektura

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Zabbix    │     │   Apache    │     │   Proxmox   │
│   Server    │     │   Server    │     │   Server    │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       │ SSH               │ SSH               │ SSH
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │   n8n Server    │
                  │  /home/n8n/logi │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │   Claude CLI    │
                  │   (Analiza AI)  │
                  └─────────────────┘
```

## Zbierane logi

| Źródło | Ścieżka | Opis |
|--------|---------|------|
| Zabbix | `/var/log/zabbix/zabbix_server.log` | Logi serwera monitoringu |
| Apache | `/var/log/apache2/error.log` | Logi błędów serwera WWW |
| Proxmox | `journalctl -p err -u pvedaemon` | Błędy hypervisora z ostatnich 24h |

## Wymagania

- **n8n** - platforma automatyzacji
- **Claude CLI** - zainstalowany na serwerze n8n (`claude` command)
- **SSH** - dostęp do wszystkich serwerów źródłowych
- Odpowiednie uprawnienia do odczytu logów na każdym serwerze

## Konfiguracja

### 1. Credentials SSH

Skonfiguruj w n8n credentials SSH dla każdego serwera:
- Serwer Zabbix
- Serwer Apache  
- Serwer Proxmox
- Serwer n8n (lokalny)

### 2. Ścieżki

Upewnij się, że katalog `/home/n8n/logi/` istnieje na serwerze n8n:

```bash
mkdir -p /home/n8n/logi/proxmox
```

### 3. Uprawnienia Apache

Workflow kopiuje logi Apache do `/tmp` z odpowiednimi uprawnieniami. Użytkownik SSH musi mieć możliwość wykonania `sudo` bez hasła dla tych komend lub należy dostosować workflow.

## Przepływ workflow

1. **Manual Trigger** - ręczne uruchomienie
2. **Zabbix** - pobranie i upload logów
3. **Apache** - skopiowanie do `/tmp`, pobranie i upload
4. **Proxmox** - pobranie przez journalctl, konwersja do pliku, upload
5. **Analiza AI** - Claude analizuje wszystkie zebrane logi

## Rezultat

Agent AI generuje raport zawierający:
- Wykryte błędy i ostrzeżenia
- Problemy wymagające uwagi
- Rekomendacje dotyczące rozwiązania

## Dostosowanie

### Dodanie nowego źródła logów

1. Dodaj nowy node SSH do pobrania logów
2. Podłącz go do ścieżki przed nodem "Analiza Logów Przez Agenta"
3. Upewnij się, że logi trafiają do `/home/n8n/logi/`

### Zmiana promptu analizy

Edytuj komendę w nodzie "Analiza Logów Przez Agenta":

```bash
claude -p "Twój własny prompt do analizy..."
```

## Harmonogram

Workflow jest domyślnie uruchamiany ręcznie. Aby uruchomić automatycznie, zamień "Manual Trigger" na "Schedule Trigger" i ustaw odpowiedni cron (np. codziennie o 6:00).

## Licencja

MIT

## Autor

Utworzono z użyciem n8n i Claude AI.
