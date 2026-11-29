# zBitx V2 Panel

[Polski](#polski) · [English](#english)

![Podgląd ekranu zBitx V2 z danymi demonstracyjnymi / zBitx V2 screen preview with demo data](panel-preview.png)

## Polski

Alternatywny firmware panelu **zBitx V2 z Raspberry Pi Pico W i ekranem ILI9488 480 × 320**. Panel obsługuje dotyk i jeden enkoder z przyciskiem.

- Duży odczyt VFO, wpisywanie częstotliwości w kHz i wybór kroku strojenia cyfrą.
- Widmo i wodospad z oznaczeniami planu IARU Region 1.
- Pamięć częstotliwości pasm w fonii i automatyczny wybór USB lub LSB.
- Aktualne dekody FT8 z oznaczeniem stacji znalezionych w pobranym dzienniku QSO.
- Regulacja `WPM`, `PITCH` i `BW` w CW/CWR oraz ostrzeżenie dla pakietu LiPo 2S.

### Wgrywanie

1. [Pobierz firmware UF2](zbitx-v2-panel-picow.uf2?raw=1).
2. Przytrzymaj **BOOTSEL** na Pico W panelu i podłącz je przez USB.
3. Gdy pojawi się dysk **RPI-RP2**, zwolnij przycisk i skopiuj na dysk plik `.uf2`. Pico W uruchomi się ponownie.

Przytrzymaj przycisk enkodera, aby wybrać pole. Naciśnij krótko, aby je aktywować. Krótkie naciśnięcie przy aktywnym polu VFO otwiera klawiaturę częstotliwości.

Ilustracja przedstawia interfejs z danymi demonstracyjnymi.

**Uwagi mile widziane.** Błędy i propozycje zmian możesz zgłaszać w [Issues](https://github.com/zorroAP50/zbitx2-panel/issues).

## English

Alternative firmware for the **zBitx V2 front panel with a Raspberry Pi Pico W and a 480 × 320 ILI9488 display**. The panel supports touchscreen input and a single rotary encoder with a push button.

- Large VFO readout, direct frequency entry in kHz and digit-based tuning steps.
- Spectrum and waterfall with an IARU Region 1 band-plan guide.
- Per-band voice frequency memory and automatic USB or LSB selection.
- Current-cycle FT8 decodes with markers for stations found in the downloaded QSO log.
- CW/CWR controls for `WPM`, `PITCH` and `BW`, and a 2S LiPo low-voltage warning.

### Installation

1. [Download the UF2 firmware](zbitx-v2-panel-picow.uf2?raw=1).
2. Hold **BOOTSEL** on the front panel Pico W and connect it by USB.
3. When the **RPI-RP2** drive appears, release the button and copy the `.uf2` file onto the drive. The Pico W restarts automatically.

Hold the encoder button to enter control selection. Press briefly to activate the selected control. A short press while the VFO readout is active opens the frequency keypad.

The illustration shows the interface layout with demonstration data.

**Feedback is welcome.** Use [Issues](https://github.com/zorroAP50/zbitx2-panel/issues) for bug reports and suggestions.

### Upstream project / Projekt bazowy

[Ashhar Farhan’s zBitx V2 front-panel firmware](https://github.com/afarhan/zbitxv2_front_panel) · [HF Signals zBitx V2](https://www.hfsignals.com/index.php/zbitx-v2/) · [IARU Region 1 HF Band Plan](https://www.iaru-r1.org/wp-content/uploads/2021/06/hf_r1_bandplan.pdf)

