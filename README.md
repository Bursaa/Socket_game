# Multiplayer Rock Paper Scissors

Prosta gra „kamień, papier, nożyce” dla dwóch graczy. Graficzny klient
napisany w Pygame łączy się z serwerem TCP, który zestawia graczy w pary
i przekazuje ich ruchy.

## Funkcje

- Gra dla dwóch graczy połączonych z tym samym serwerem.
- Graficzny interfejs z wyborem: Rock, Paper lub Scissors.
- Wyświetlanie ruchów graczy oraz wyniku rundy.

## Wymagania

- Python 3
- Pygame (`pygame`)
- Dostęp do sieci między klientami a serwerem
- Wolny port TCP `5555`

## Instalacja

Zainstaluj Pygame:

```bash
python -m pip install pygame
