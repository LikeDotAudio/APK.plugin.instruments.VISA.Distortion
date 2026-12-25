# Development ideas — INSTRUMENT.Distortion

← [Notes and Ideas](INDEX.md)

These are directions that the code and its history show. They are not a plan. Roadmap items live only in the APK.audio `roadmap.htm`.

## A real analyser panel

The command table already has the generator, the sweep and the meters. The panel block is the part that does not use them yet.

## Four roles in one box

`thing.json` gives inputs, metering, monitoring and source. A patch drawing can treat the analyser as both ends of a signal chain.

## Selector and individuals

Each SET with options exists as one selector and as one command for each option.
