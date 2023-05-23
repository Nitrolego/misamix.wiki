# Welcome to the MisaMix User Guide!
The current release only works on Windows!

## Required:
1. [ffmpeg](https://phoenixnap.com/kb/ffmpeg-windows)

## Optional (for development):
1. [pydub](https://github.com/jiaaro/pydub)
2. [babel](https://babel.pocoo.org/en/latest/)

## To use the script
1. Load the zip folder of the TETR.IO compatible soundpack into ./before
2. Run the script "misamix.py"
3. The converted audio files should be found in ./after/sfx/default

## To use the GUI
1. Run the exe.
2. Select the location of the zip folder of the TETR.IO compatible soundpack with the "Browse" button on the first row. (Default=./before)

[[https://github.com/Nitrolego/misamix/blob/master/guide/misamixguide1.png|alt=misamixguide1]]

3. Select the output location of the audio files with the "Browse" button on the second row. (Default=./after/sfx/default)

[[https://github.com/Nitrolego/misamix/blob/master/guide/misamixguide2.png|alt=misamixguide2]]

4. Click Run.

[[https://github.com/Nitrolego/misamix/blob/master/guide/misamixguide3.png|alt=misamixguide3]]

5. The specified output folder should contain the converted audio files.

## After conversion
1. Copy the sfx folder into MisaMino's sound/sfx folder
* Note that MisaMino only accept audio nested in "sfx/default", so putting the converted files in the sfx folder will not work
2. enjoy new sound effects!
