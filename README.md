# MSX
Deze repository bevat de sources en andere dingen die ik gemaakt hebt voor MSX tussen 1985 en ca. 1995.
Veel ervan zijn gepubliceerd in
[MSX Computer Magazine](https://msxcomputermagazine.nl/).

## Software

- [dsort](./dsort/README.md)
- [fdate](./fdate/README.md)
- [ftime](./ftime/README.md)
- [joysor](./joysor/README.md)
- [koppie](./koppie/README.md)
- [mousor](./joysor/README.md)
- [old](./old/README.md)
- [padkey](./padkey/README.md)
- [printerutils](./printerutils/README.md)
- [sw (stopwatch)](./sw/README.md)
- [tracer](./tracer/README.md)


## Compiler
De compiler die ik gebruikte was Hisoft Devpac 80 
(zie [cpcwiki](http://www.cpcwiki.eu/index.php/Hisoft_Devpac_80) 
of [Generation MSX](https://www.generation-msx.nl/software/hisoft/devpac80/2494/))

De tapstops stonden soms op rare plekken in de source (.GEN) files. Hier staat daarom ook altijd een .GEN.TXT
file waarin de tabs omgezet zijn naar spaties.


## Emulatoren
[WebMSX](https://webmsx.org/)

[OpenMSX](https://openmsx.org/)

[BlueMSX](http://bluemsx.msxblue.com/)

[Overzicht emulator zone](http://www.emulator-zone.com/doc.php/msx/)


## 🏛️ Historische Publicaties & MCM Referenties

Veel van de utilities in deze repository zijn destijds ontwikkeld voor of gepubliceerd in het toonaangevende Nederlandse **MSX Computer Magazine (MCM)** (later bekend als *MSX Computer & Club Magazine* / *MCCM*), of verschenen op de bijbehorende coverdisks en in de welbekende **Listingboeken**. 

Dankzij het online archief van [msxcomputermagazine.nl](https://www.msxcomputermagazine.nl/) kun je de originele pagina's en uitgaven direct online raadplegen:

### 🔍 Tracer (`tracer.tsr`)
*   **Publicatie:** Uitgebreid gereviewd en besproken in:
    *   [MSX Computer Magazine #54 (juni 1992)](https://www.msxcomputermagazine.nl/archief/mcm-54/) — *Nieuws van het MST: Tracer de ultieme Basic-tool?* ([bladerkamer, p. 24](https://www.msxcomputermagazine.nl/mcm-bladerkamer/?nr=54&pag=24))
    *   [MSX Computer Magazine #55 (juli/augustus 1992)](https://www.msxcomputermagazine.nl/archief/mcm-55/) — *Tracer: Basic wordt een eitje* ([bladerkamer, p. 40](https://www.msxcomputermagazine.nl/mcm-bladerkamer/?nr=55&pag=40))
*   **Achtergrond:** Ontwikkeld onder de vlag van het **MST (MSX Software Team)** als een geavanceerde, MemMan-compatibele TSR (Terminate and Stay Resident) debugger. Waar de standaard MSX-BASIC `TRON`/`TROFF` commando's de grafische schermen verstoorden, liet Tracer ontwikkelaars via een elegant pop-up venster (`CMD TRACER`) regel voor regel door hun BASIC-code stappen zonder de actieve schermmodus te beïnvloeden.

### 🐭 Mousor (`mousor.tsr`)
*   **Publicatie:** Geïntroduceerd in [MSX Computer Magazine #52 (maart 1992)](https://www.msxcomputermagazine.nl/archief/mcm-52/) — *MouSor: overal muizen* ([bladerkamer, p. 29](https://www.msxcomputermagazine.nl/mcm-bladerkamer/?nr=52&pag=29)). De bijbehorende coverdisk (**MCM-D51**) bevatte de BASIC-installatiecode om de TSR in het mappergeheugen te laden. Tevens te vinden op de [MCM Verzameldisks](https://www.msxcomputermagazine.nl/mcm-verzameldisks/) onder het bestand `MCM-T1_Utilities.dsk`.
*   **Achtergrond:** Een slimme TSR-driver die muisbewegingen direct vertaalde naar cursortoets-signalen, waardoor klassieke toetsenbord-gestuurde software en spelletjes ineens soepel met een MSX-muis te besturen waren.

### 🕹️ Joysor (`joysor.tsr`)
*   **Publicatie:** Oorspronkelijk gepubliceerd in [MSX Computer Magazine #11 (november 1986)](https://www.msxcomputermagazine.nl/archief/mcm-11/) ([bladerkamer, p. 12](https://www.msxcomputermagazine.nl/mcm-bladerkamer/?nr=11&pag=12)). Vanwege de grote populariteit is de listing later herpubliceerd in [MSX Listingboek 2](https://www.msxcomputermagazine.nl/archief/listingboek-2/) (1988) en verzameld op de [MCM Verzameldisks](https://www.msxcomputermagazine.nl/mcm-verzameldisks/).
*   **Achtergrond:** De joystick-tegenhanger van Mousor, die joystick-richtingen omzet in cursortoetsen om keyboard-only games eenvoudig met een pookje te kunnen spelen.

### 💾 Koppie (`koppie.gen` / `koppi2d.gen` / `kopp64.gen`)
*   **Publicatie:** Oorspronkelijk gedocumenteerd in [MSX Computer Magazine #18 (november 1987)](https://www.msxcomputermagazine.nl/archief/mcm-18/) ([bladerkamer, p. 50](https://www.msxcomputermagazine.nl/mcm-bladerkamer/?nr=18&pag=50)). Geavanceerdere smaken (voor 2 drives en 64KB MSX2) volgden in [MSX Computer Magazine #25 (september 1988)](https://www.msxcomputermagazine.nl/archief/msxdos-25/) ([bladerkamer, p. 78](https://www.msxcomputermagazine.nl/mcm-bladerkamer/?nr=25&pag=78), rubriek *Programma Service*). De volledige listings stonden tevens in [MSX Listingboek 2](https://www.msxcomputermagazine.nl/archief/listingboek-2/) en op de [MCM Verzameldisks](https://www.msxcomputermagazine.nl/mcm-verzameldisks/).
*   **Achtergrond:** Een uiterst efficiënt disk-kopieerprogramma. De repository bevat diverse geoptimaliseerde smaken, waaronder de `KOPP2D` variant (voor systemen met twee fysieke diskdrives) en `KOPP64` (geoptimaliseerd om maximaal gebruik te maken van het 64KB RAM segment op MSX2 machines).
