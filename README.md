Uart ovladá LED 
===========================

Účel/Zadání/Funkce
-----------------------
pomocí klávesy 1234567890 ovládám rychlost blikání LED.


Schema zapojení
-----------------------

![schema zapojení](./docs/schema.png)

Popis funkce
-----------------------

1. LED bliká rychlostí, která je uložená v proměnné.
2. UART1 má povoleno přerušení.
3. ISR (Interrupt service routine - podprogram obsluhy přerušení) od UART1-RX nastavuje tuto proměnnou.





Zhodnocení
-----------------------



ToDo
-----------------------

* tohle

