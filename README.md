# Z80 Micro Suite

Calendario, editor a righe e posta locale per Z80 MiniOS. Le tre applicazioni saranno binari separati in assembly Z80 e useranno l'interfaccia del sistema per console e disco.

- [Progetto hardware e guida al collaudo](HARDWARE.md)
- [Manuale illustrato di montaggio e collegamento (.docx)](docs/Manuale-Z80-RevA.docx)
- [Schema elettrico generale, tavola A3](docs/Schema-elettrico-Z80-RevA.png)
- [Schema di dettaglio, UART e connettori](docs/Schema-elettrico-Z80-RevA-dettaglio.png)
- [Progetto KiCad modificabile e PDF vettoriale](docs/kicad/)
- [Repository del bootloader e del micro OS](https://github.com/ares-bortolussi-87/z80-minios)

La ROM di riferimento avvia il primo kernel da CompactFlash e può aprire il ponte tra console e modem. Le applicazioni seguiranno la prima versione dell’interfaccia di MiniOS, dopo la definizione dei servizi per file persistenti.
