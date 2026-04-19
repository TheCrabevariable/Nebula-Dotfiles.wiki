As you could see in .zshrc there is some alias and one of them is zeta for ollama.
what is ollama ? 

Ollama is a mean to host ai model localy wich i am experimenting with.

here how to install it

`sudo pacman -S ollama `
{if you want gpu passtrough look to your package manager}

once you have ollama you will need to search for a model on ollama website, the higher the parameter the harder it is to run
i choose llama3.2:1b
so i need to install it with 

`ollama pull llama3.2:1b`
(it will download the model on your machine)

after you can use systemctl to start ollama with the pc (important for server with openwebui or others)

to get your model running and talk to it (if you alsa have the same than me you can write zeta and it will run) you will need to use this command
`ollama run "modelname"`


IF you wish to load Ollama from another machine  

Run these commands:

`sudo systemctl edit ollama.service`

This opens an editor. Add these lines:

[Service]

Environment="OLLAMA_HOST=0.0.0.0:11434"

Environment="OLLAMA_ORIGINS=*"

Save and exit, then:

`sudo systemctl daemon-reload`

`sudo systemctl restart ollama`

Verify it's listening:

`ss -ltnp | grep 11434`

You should see *:11434 or 0.0.0.0:11434 instead of 127.0.0.1:11434.
Then from the other PC, access it 

`OLLAMA_HOST={IP OF OLAMA PC}:11434 ollama run {Model}`

AND IF you want a openwebui you could do it with docker 

`sudo docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main`

and connect to it with either

`http://{IP ADDRESS of server}:3000`

or 

`http://localhost:3000`

if on this pc

if you want to update docker openwebui

`sudo docker rm -f open-webui && sudo docker pull ghcr.io/open-webui/open-webui:main && sudo docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main`

