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

