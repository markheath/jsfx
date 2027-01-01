# Mark Heath's REAPER effects and scripts

My customizations for [REAPER](https://www.reaper.fm/): ports of some Airwindows plugins, MIDI and utility effects, scripts, and MIDI note names for EZDrummer.

## Installing

1. Install [ReaPack](https://reapack.com/).
2. In REAPER, choose **Extensions > ReaPack > Import repositories** and paste in this URL:

   `https://raw.githubusercontent.com/markheath/jsfx/main/index.xml`

3. Choose **Extensions > ReaPack > Browse packages** and search for "Mark Heath".

## Airwindows ports

JSFX ports of plugins by [Airwindows](https://www.airwindows.com/).

- **Baxandall**: EQ
- **Bright Ambience 3**: reverb
- **Console7**: saturation
- **Galactic**: reverb
- **NC-17**: loudness
- **PurestAir**: EQ
- **PurestGain**: gain
- **Tape Delay 2**: delay
- **ToTape6**: tape
- **Verbity**: reverb

## MIDI effects

- **MIDI Channel Filter**: removes all MIDI notes that are not on the chosen channel

## Utility effects

- **Mono Bass**: makes everything below a cutoff frequency mono

## Scripts

- **Auto-riser** (beta): turns the selected item into a reversed reverb riser. It needs Valhalla Supermassive, with a preset named "Synth Cloud".

## EZDrummer MIDI note maps

Note names for REAPER's MIDI editor. To use one, load it from the note names options in the MIDI editor's **File** menu.

- **EZDrummer**: Pop Rock
- **EZDrummer 2**: Modern, Vintage
- **EZDrummer 3**: Bright Room, Main Room, Tight Room
- **EZX**: Americana, Claustrophobic, Funkmaster, Gospel, Hip-Hop, Latin Percussion, Nashville, Number 1 Hits, Synthwave, Twisted Kit

## License and credits

This repo is [MIT licensed](https://github.com/markheath/jsfx/blob/main/LICENSE), except for code by other authors:

- The Airwindows ports are based on [code by Chris Johnson](https://github.com/airwindows/airwindows), also under the MIT license (see `Airwindows/LICENSE`).
- `MIDI/cc_to_note.jsfx` is [by Tale](https://forum.cockos.com/showpost.php?p=1107148&postcount=6). It is not covered by this repo's license, and is not published in ReaPack.
