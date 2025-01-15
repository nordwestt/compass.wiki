## Welcome to the Compass wiki!

I'll try to document as much as I can about this Software to empower you, the User. 

This project tries to align with a few guiding values:
- Decentralization
- Privacy
- Robustness

This can, in many cases, be inconvenient. However, convenience is often the tradeoff for these values.
I will, however, try my best to make it as convenient as possible. 

This project is built to function with Ollama, an open-source local server for hosting LLM's (large language models). 
Although you may use this project entirely without using Ollama, I highly recommend using it as it benefits from the 3 primary values of this project.


## Installing Ollama

On your computer, please head to [Ollama's site](https://ollama.com/download) and follow the instructions for your platform.

### Opening access
To pair your phone with your computer, your computer must allow incoming connections. 
This is a little bit different for each platform:

#### Windows

1. Open the Settings (Windows 11) or Control Panel (Windows 10), and search for Environment Variables.
![image](https://github.com/user-attachments/assets/3905d958-1de4-40f6-b30f-29e88d01a7a6)
2. Click on Edit environment variables for your account.
3. Add or edit the variable for OLLAMA_HOST and set its value to 0.0.0.0:11434.
![edit-path-env-var](https://github.com/user-attachments/assets/60b57491-934a-4634-b6ca-644e02182054)
4. Click OK/Apply to save the changes.
5. Restart the Ollama application from the Start menu.

#### Linux

1. Edit the systemd service by calling systemctl edit ollama.service.
2. Add the following line under the [Service] section:
``` bash
   [Service]
   Environment="OLLAMA_HOST=0.0.0.0:11434"
```
3. Save and exit the editor.
4. Reload systemd and restart Ollama:
``` bash
   sudo systemctl daemon-reload
   sudo systemctl restart ollama
```

#### MacOS

1. Open the Terminal app.
2. Use launchctl to set the environment variable:
``` bash
   launchctl setenv OLLAMA_HOST "0.0.0.0:11434"
```
    
3. Run Ollama as a server:
``` bash
   ollama serve
```


