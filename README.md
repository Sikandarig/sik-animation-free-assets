# SIK Animation Free: map assets

Download mirror for the **SIK Animation (Free edition)** Claude skill. Claude Free accounts can reach GitHub but not NASA or Hugging Face, so the skill downloads these files from here. Nothing in this repository is code you need to run yourself.

| Folder | What it is | Source and licence |
| --- | --- | --- |
| `nasa/world.jpg` | NASA Blue Marble: Next Generation with topography and bathymetry, July 2004, whole world, 21600 × 10800 | NASA Earth Observatory / Visible Earth. Public domain (NASA imagery is not copyrighted). Credit: "NASA Earth Observatory (Blue Marble)" |
| `nasa/A1.q1.jpg` … `nasa/D2.q4.jpg` | The same imagery at 500 m per pixel: each of NASA's 8 tiles (A1–D2, 90° × 90°) cut into 4 quarters of 10800 × 10800 px (q1 north-west, q2 north-east, q3 south-west, q4 south-east) | As above |
| `relief5/x_y.jpg` | NASA GIBS "BlueMarble_ShadedRelief" Web Mercator tiles, zoom level 5 (32 × 32 tiles), used for the historic parchment maps | NASA GIBS / EOSDIS. Public domain. Credit: "Relief: NASA Blue Marble Shaded Relief" |
| `whisper-base/` | faster-whisper conversion of OpenAI Whisper "base" (multilingual), used to time the voiceover. `model.bin` is split into parts under 50 MB; the skill joins them and checks `model.bin.sha256` | OpenAI Whisper (MIT licence), CTranslate2 conversion by Systran (MIT licence) |

When you publish videos made with the skill, add to the description: "Satellite imagery: NASA Earth Observatory (Blue Marble)".
