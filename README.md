# The Bilingual Bulletin reel maker

Hindi + English vertical news reels.

    pip install pillow
    python3 skills/bulletin-film/scripts/bulletin_reel.py skills/bulletin-film/news.json reel.mp4 --voice voice.m4a

ffmpeg must be installed. Leave out `--voice` for a silent video.
To add the skill to a coding agent: `bash install.sh bulletin-film`

Includes `cinematic-film` by exploraX (MIT License, see LICENSE). Its own engine needs
skia-python and was not changed or tested here; it is not suited to Hindi text as is.
