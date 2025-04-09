First of all. Wanna to express gratitude to the original author, this is wonderful and very helpful tool.

In this PR I added a fix for saving file with speakers, added a complex requirements file to install all dependencies to get the tool working fast. My working environment was clean so there should not be any excess ones. Recommend you to use venv or accurately/clean manage your environment manually. 

So, to use the tool:
- Install **python 3.9.9** and pip 21.2.4 _(this pip version should be bundled with the mentioned python version)_
- Install **ffmpeg** on your system and make sure it's accessible via PATH
- **Clone** the repo (this one you are exploring) **and cd** to its folder
- **Install** python **dependencies** with **requirements.complex.txt**
`pip install -r .\requirements.complex.txt`
- Register **an account on huggingface.co**, create an **access token** with read access to repos, then copy the token to _pyannote_whisper/cli/transcribe.py_ `pipeline = Pipeline.from_pretrained("pyannote/speaker-diarization",
                                            use_auth_token="HUGGINGFACE_CO_ACCOUNT_ACCESS_TOKEN")`
- Being logged in with your created account, browse to **pyannote/speaker-diarization** and **pyannote/segmentation** **on huggingface.co** and apply form **to get access** to them.

So, then, being cd'ed to the project folder, you are able to use the tool to transcribe an audio file this way
`python -m pyannote_whisper.cli.transcribe "PATH_TO\YOUR_AUDIO_FILE.wav" --language Your_target_language --model turbo --task transcribe --diarization True -o . --output_format VTT --verbose True`
_It's just an example, adjust arguments to your needs._
