## Step by step

1. Download and install [Node.js](https://nodejs.org)
2. Download and install [FFmpeg](https://www.ffmpeg.org/download.html) or [Libav](https://libav.org/download/) __*__
3. Download [DiscordDJ](https://github.com/Guichaguri/DiscordDJ/releases)
4. Install DiscordDJ by running `setup-bot.bat` or `setup-bot.sh` __**__

__*__ You can skip this step if you are using the "Windows with ffmpeg" build. You also need `ffmpeg` or `libav` available in PATH

__**__ The installation process will guide you to the basic configuration of the bot. It will ask for the bot login and password, the voice channel invite link and it will check if FFmpeg and Libav are installed correctly

## Running

After the installation is done, you can run `start-bot.bat` or `start-bot.sh` to start the bot.

## Troubleshooting
* **The encoder was not found.**
  * Try reinstalling FFmpeg or Libav
  * Add FFmpeg or Libav to PATH manually
   (You can follow [this guide](http://www.wikihow.com/Install-FFmpeg-on-Windows) for Windows)
  * Set the `encoder-path` in the config to the path where the encoder is located
   (Example: `C://ffmpeg/bin/ffmpeg.exe`)
* **SyntaxError: Unexpected token >**
  * Update NodeJS to [support ES6](https://nodejs.org/en/docs/es6/) features

Questions? Read the [[FAQ|FAQ]] or [open an issue](https://github.com/Guichaguri/DiscordDJ/issues/new)