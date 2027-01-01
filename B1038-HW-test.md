# B1038 · Geräteprüfung
FMooP hat für den 01.01.2027 beide Hardwaretests als bestanden bestätigt:
Akai Force und MPC One Gen2, jeweils mit Firmware 3.11.0.
Die [Testergebnisse](tested.json) gelten für B1038. Die folgende Checkliste
beschreibt den Prüfablauf und enthält keine Einzelmesswerte.

Gerät, Firmware, Samplerate, Puffer, Projekttyp und Abweichungen notieren.
Mit niedrigem Abhörpegel und gesicherter Projektkopie beginnen.

1. In einem leeren Projekt alle vier Synth/FX-Paare laden. Die Namen in den
   Modulen, den Presetfeldern und den Editoren müssen zusammenpassen.
2. Am Anfang und Ende jeder Liste die Pfeile in beide Richtungen prüfen.
   Einmal tippen muss genau einen Eintrag wählen. Wertfeld antippen,
   DATA drehen und prüfen, ob der erwartete Parameter den Fokus erhält.
3. Auf MAIN die Q-Links in SCREEN benutzen. Acht Synth-Makros einzeln prüfen,
   mit Q-CTRL auf FX wechseln, jede der acht FX-Kacheln über Q-Link und
   Touch schalten. Bei CreaturesX8 besonders EQ und PITCH vergleichen.
4. Eine Note halten. ARP betätigen, Release aufziehen und die übrigen
   Regler der unteren Reihe bedienen. Keinen unbeabsichtigten ARP-Wechsel zulassen.
5. Über SYNTH zu OSC gehen. Alle sechs Seiten beider Synths prüfen. Über
   MAIN zurückkehren. Die elf FX-Tabs unten einschließlich ROUTE und GLOBAL
   prüfen. Auf der Force den rechten Bildrand mit eingeblendeter Sidebar prüfen.
6. EQ oder PITCH wählen, Projekt sichern und auf Hardware neu laden.
   Zurück zu MAIN wechseln und alle acht Q-Links testen.
7. Presets Deep Pulse Drone, PD Duo Cinema UX, PD Afterglow WM und
   PL Laser Drop WX mit vier Tönen, Programmwechseln und langen Ausklängen
   testen. Bei hörbaren Aussetzern Preset und Situation protokollieren.
8. Speichern und neu laden. Projektzustand, Q-CTRL, Stern bei Änderungen,
   Host-Automation und Klang mit der gesicherten B1033-Kopie vergleichen.
9. TIME und SPACE einzeln und gemeinsam prüfen. Mit gehaltenen Akkorden
   Delay-Zeit, Modulation und Feedback bewegen. Crystal und Multihead
   umschalten, Hallfahnen und Bypass auf Sprünge oder Aussetzer prüfen.
10. Vor weiteren Effekten den Plugin-Ausgang bei Unity Gain aufnehmen.
    Erst normale Presets vergleichen, dann bei niedrigem Abhörpegel ein
    lautes Patch testen. Sample Peak, Stereobild und Erholung protokollieren.
    Die Host-Summe kann auch bei begrenzten Einzelspuren übersteuern.
11. Gleiche Sequenz bei gleicher Projektauslastung zehnmal abspielen.
    Bei Störungen Position, aktives Modell, Stimmenzahl und Systemlast erfassen.
    Speicheranzeige beim Laden mehrerer Instanzen und Ladezeit vergleichen.
12. Pitch auslenken und Projektkopie laden. Prüfen, ob die Rückkehr zur
    Mittelstellung dem gewünschten Verhalten auf dem Gerät entspricht.
13. Programme 31 → 32 → 33 und zurück aufrufen (nullbasiert). Slot 32 muss
    Floating Fifth zeigen. Alte Projektkopie mit Slot 32 laden, Klang und Werte
    vergleichen, unter neuem Namen sichern und erneut laden.
14. Gehaltene Note per externem MIDI-Bend nach unten und oben bewegen.
    Auf Mitte zurückkehren, auf hörbare Tonhöhenänderung und Reset prüfen.
    Befunde pro Gerät mit Firmware und Archiv-Prüfsumme dokumentieren.
15. Bei WAHN&SINN OSC1 Wave ändern und auf MAIN zurückkehren: Diagramm und
    alle acht Fader mit den Werten im Editor vergleichen. Bei ÜBEL&GEMEIN
    obere und untere Encoderreihe einzeln bewegen und das Mittel-Display prüfen.
16. Programme 63 und 77 wiederholt unter Projektlast spielen und Aussetzer
    protokollieren. Der Linux-Sweep ist kein Nachweis der Zielgeräte-Latenz.
17. Gegen B1037 mit derselben Projektkopie, Firmware und Auslastung testen.
    Vor und nach dem Laden Zeit und freien Speicher erfassen. Bei 1, 2 und
    4 Instanzen die identische Sequenz prüfen, zuerst ohne Automation, dann
    mit Master-Fahrten, Q-Links und Programmwechseln. CPU und Aussetzer notieren.
18. Alle elf FX-Tabs mit beiden Engines prüfen. Regler langsam über den ganzen
    Weg bewegen, Modellwechsel und Bypass testen. Auf fehlende oder falsch
    zugeordnete Beschriftungen, Symbole und Animationsframes achten.
