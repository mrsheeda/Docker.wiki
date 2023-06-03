* **Test Docker after installation**

_docker run hello-world_

Note: Make sure Docker Enginer (Docker Desktop) or Docker Daemon is running before executing above command.


***

* **Getting Shell of a Container**

_docker run -it ubuntu bash_

This command instructs Docker to pull the Ubuntu image (if not already available locally) and start a new container based on that image. The -it option allocates a pseudo-TTY and allows interactive input/output. The bash command at the end starts an interactive Bash shell within the Ubuntu container.

Note: If above command do not work on windows, I am using git command line client and above command is not working because it do not recognize as TTY device. TTY refers to a pseudo-terminal or a text-based interface that allows interaction with command-line programs. Use below command

_winpty docker run -it ubuntu bash_

![image](https://github.com/mrsheeda/Docker/assets/59265997/43829ad8-8bd5-4737-bbe0-f5ad66e2987c)

Use EXIT command to exit from container.

***

* **ANOTHER EXAMPLE**

_docker run -it python:3.9_

Executing this command will start an interactive session inside the Python 3.9 container, allowing you to run Python commands and scripts

![image](https://github.com/mrsheeda/Docker/assets/59265997/5f1fe111-b4c6-44cd-a362-d88fa07a2d9f)

If we will try to install any library, it won't work as we have Python interactive session rather the Linux interactive bash session 

![image](https://github.com/mrsheeda/Docker/assets/59265997/1d098f82-6903-4804-8ea2-71705a00ff11)

* * Install Library on Run time (entrypoint)

docker run -it --entrypoint=bash python:3.9

Now, we can install pandas library.

![image](https://github.com/mrsheeda/Docker/assets/59265997/c93ba5ea-eece-46eb-b6f9-1c703cf5574d)

**Whenever we leave the container, all the changes like installation of library (panda) will disappear and we need to re-install it again**
## That's where we use DOCKERFILE

***

* **DOCKERFILE Sample**

 FROM python:3.9
 RUN pip instlal pandas
 ENTRYPOINT [ "bash" ]

In this Dockerfile:

* **FROM python:3.9** sets the base image to Python 3.9.
* **RUN pip install pandas** installs the pandas library using pip within the container.
* **ENTRYPOINT [ "bash" ]** specifies that the container should start with the bash shell as the entry point.

Now, We will execute the command **_docker build -t test:pandas ._**

![image](https://github.com/mrsheeda/Docker/assets/59265997/ee04a887-053a-4d75-bdc7-b371e8f309b1)

Get the entrypoint in the Container, use below command

_docker run -it test:pandas_

![image](https://github.com/mrsheeda/Docker/assets/59265997/c5f6da0a-1c8c-4b9a-b98c-4a0f8f4701bd)

**Show Docker Images**
_docker images_

![image](https://github.com/mrsheeda/Docker/assets/59265997/08cf8ccd-af8c-4257-a42f-a8ab3f9671c5)

**Remove Docker Image**

_docker rmi -f <ImageID>_

![image](https://github.com/mrsheeda/Docker/assets/59265997/4446e856-5567-4e80-be25-d746c4f0c0ac)




***
