To format a sound to use with an Alexa device, I have uploaded everything to an S3 bucket. The following command downsamples the audio to a usable quality.

```ffmpeg -i <input-file> -ac 2 -codec:a libmp3lame -b:a 48k -ar 16000 <output-file.mp3>```