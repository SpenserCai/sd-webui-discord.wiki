## Preparation

### OS 
The following systems have been tested and theoretically support all x64 Windows and Linux systems
- Ubunutu 22.04
- Windows 10
- Windows 11
### Stable Diffusion Webui
Ensure that your "stable-diffusion-webui" version and extension meet the following requirements

**Version:** >=1.6.0 

**Extensions**
- [sd-webui-segment-anything](https://github.com/continue-revolution/sd-webui-segment-anything)
- [sd-weubi-deoldify](https://github.com/SpenserCai/sd-webui-deoldify)
- [stable-diffusion-webui-rembg](https://github.com/AUTOMATIC1111/stable-diffusion-webui-rembg)
- [sd-webui-roop](https://github.com/s0md3v/sd-webui-roop)
- [sd-webui-controlnet](https://github.com/Mikubill/sd-webui-controlnet)

### Discord App

Create a bot account on Discord and get the token. [How To Create Discord App](https://discord.com/developers/docs/getting-started).

## Using Release Version

1. Download [lastest](https://github.com/SpenserCai/sd-webui-discord/releases/latest) version
2. Configuration and Startup
```bash
tar -zxvf sd-webui-discord-release-v*.tar.gz # unzip the release package
cd sd-webui-discord-release-v*/release/
```
Edit the `config.json` file and fill in the token and other information.
```json
{
    "sd_webui":{
        "servers":[
            {
                "name":"webui-1",
                "host":"127.0.0.1:7860",
                "max_concurrent":5,
                "max_queue":100,
                "max_vram":"20G"
            }
        ]
    },
    "discord":{
        "token":"<your token here>",
        "server_id":"<your servers id here if empty all servers>"
    }
}
```
If you want set default value with sd-webui
```json
{
    "sd_webui":{
        "servers":[...],
        "default_setting": {
            "cfg_scale": 8,
            "negative_prompt": "bad,text,watermask",
            "height":1024,
            "width":1024,
            "steps":32,
            "sampler":"Euler",
            "sd_model_checkpoint":"sd_xl_base_1.0.safetensors [31e35c80fc]"
        }
    }
    ...
}
```
If you want to enable the User Center
```json
{
  ...
  "user_center":{
        "enable":false,
        "db_config":{
            "type":"sqlite", // support mysql and sqlite
            "dsn":"./user_center.db"
        }
  }
  ...
}
```
If you want disable return info in img2img and txt2img
```json
{
  ...
  "disable_return_gen_info":true
  ...
}
```
Start The Bot
```bash
# if you can't connect discord,you need use proxy and run this command:
# export https_proxy=http://127.0.0.1:8888;export http_proxy=http://127.0.0.1:8888;
./sd-webui-discord
```

## Build
The compilation script already has the function of cross compilation. Executing the following commands in Linux can complete the compilation of both Windows and Linux versions simultaneously:
```bash
bash build.sh
```