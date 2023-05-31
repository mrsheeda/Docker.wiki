* **Test Docker after installation**

_docker run hello-world_

Note: Make sure Docker Enginer (Docker Desktop) or Docker Daemon is running before executing above command.

![image](https://github.com/mrsheeda/Docker/assets/59265997/4fab52c2-8a3d-4ae0-862e-aa5a1aa0ce6b)


***

* **Getting Shell of a Container**

_docker run -it ubuntu bash_

This command instructs Docker to pull the Ubuntu image (if not already available locally) and start a new container based on that image. The -it option allocates a pseudo-TTY and allows interactive input/output. The bash command at the end starts an interactive Bash shell within the Ubuntu container.

Note: If above command do not work on windows, I am using git command line client and above command is not working because it do not recognize as TTY device. TTY refers to a pseudo-terminal or a text-based interface that allows interaction with command-line programs. Use below command

_winpty docker run -it ubuntu bash_



 

***


