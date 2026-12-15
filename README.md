# Autoclicker

Ein einfacher Autoclicker für Linux mit Tkinter-GUI, Hotkey-Steuerung und
randomisierten Klickintervallen.

Gedacht zur Automatisierung eigener, wiederkehrender Arbeitsschritte.

## Features

- Start/Stopp per Hotkey, ohne Fensterwechsel
- Zufälliges Intervall zwischen einstellbarem Min- und Max-Wert
- Optionaler Pixel-Jitter (0-5 px) via `xdotool`
- Klickzähler
- Sauberes Beenden von GUI und Threads

## Hotkeys

| Taste | Funktion |
|-------|----------|
| `F9`  | Start / Stopp |
| `F10` | Programm beenden |
| `F11` | Klickzähler zurücksetzen |

## Voraussetzungen

- Python 3
- `pynput`
- `xdotool` (nur für den Pixel-Jitter)
- Tkinter (bei manchen Distributionen ein separates Paket)

### Installation (Arch / CachyOS)

```
sudo pacman -S python xdotool tk
python -m venv venv
venv/bin/pip install -r requirements.txt
```

### Installation (Debian / Ubuntu)

```
sudo apt install python3 python3-tk python3-venv xdotool
python3 -m venv venv
venv/bin/pip install -r requirements.txt
```

Die virtuelle Umgebung (`venv`) ist nötig, weil viele Distributionen
`pip install` ausserhalb einer venv blockieren
(Fehler `externally-managed-environment`).

## Start

```
venv/bin/python autoclicker.py
```

Ein einfaches `python autoclicker.py` findet `pynput` nicht, weil es das
System-Python statt der venv nutzt.

## Hinweise und bekannte Einschränkungen

- **Wayland:** Der Pixel-Jitter nutzt `xdotool` und damit das X11-Protokoll.
  Ob das unter Wayland funktioniert, hängt vom Compositor ab. Getestet und
  funktionsfähig unter CachyOS/Wayland mit XWayland. Auf anderen Setups kann
  die Bewegung stillschweigend ausbleiben; die Klicks selbst funktionieren
  weiterhin. Jitter lässt sich mit Wert 0 abschalten.
- Der globale Hotkey-Listener erfasst Tastendrücke systemweit, nicht nur im
  Programmfenster.

## Lizenz

MIT - siehe [LICENSE](LICENSE).
