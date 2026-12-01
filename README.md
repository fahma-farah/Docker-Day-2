# Docker-Day-2
Continuation of all you need to know about docker


Author: Fahma Farah

Yesterday I ran someone else's container (hello-world). Today I built my own: I packaged a simple HTML page into a Docker image, ran it with Apache, and viewed it in my browser.

# Table of Contents
## Task 1: Research
## Task 2: Create the Workspace
## Task 3: Create the Dockerfile
## Task 4: Build the Docker Image
## Task 5: Run the Container
## Task 6: View in the Browser
## Task 7: Leave No Zombies (Cleanup)
Reflection
Mistakes I Made and What I Learned
Troubleshooting Log
Command Cheat Sheet
##Task 1: Research
What is the difference between a Docker Image and a Docker Container?

A Docker image is a read-only template. It is the finished result of following a Dockerfile, and it holds everything needed to run an app: the base system, the software, and my files. An image on its own does nothing, it just sits there.

A Docker container is a running instance of an image. It is isolated from my computer, with its own filesystem and network.

One image can start many containers. The analogy I use: the Dockerfile is the recipe, the image is the finished cake frozen and ready, and the container is a slice I take out and serve. I can take as many slices as I want from the same cake, and each one is independent.

Dockerfile ──build──▶ Image ──run──▶ Container
 (recipe)           (template)      (running instance)
What is a Dockerfile, and why do we need one?

A Dockerfile is a plain text file of instructions that tells Docker exactly how to build an image. Docker reads it from top to bottom, and each instruction adds a layer to the image.

We need one because Docker can't guess what I want. It needs to know what to start from, what files to include, and how the app should run. The Dockerfile makes the build repeatable: anyone with the same Dockerfile gets the same image, on any machine. That solves the "it works on my machine" problem.

###Why can't Docker build an image without a Dockerfile?

Because the Dockerfile is the only place Docker gets its instructions. Without it, Docker doesn't know which base image to start from or which files to put inside, so there is nothing to build. (By default docker build looks for a file named exactly Dockerfile, with a capital D and no extension, in the build context folder.)

### What happens if you change your HTML file after building the image?

Nothing changes in the running website. When I ran docker build, the COPY instruction put a copy of index.html into the image. The image is a snapshot taken at build time, so editing the original file on my computer doesn't touch the copy inside the image. To see the change I must rebuild the image and start a new container. (I tested this practically, see Reflection.)

## Task 2: Create the Workspace

I created a project folder and an index.html file using the nano text editor.

```bash
mkdir Day2 && cd Day2
nano index.html
```
&& means "run the second command only if the first one succeeded," so I end up inside Day2. In nano: Ctrl+O then Enter to save, Ctrl+X to exit.

index.html:

html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My First Docker Site</title>
  <style>
    body { font-family: sans-serif; text-align: center; margin-top: 80px; background: #f0f4f8; }
    h1 { color: #2c3e50; }
    p  { color: #555; }
  </style>
</head>
<body>
  <h1>🐳 Welcome to my Docker + Apache site! 😊</h1>
  <h2>Hi, I'm Fahma</h2>
  <p>I'm a student learning Docker and building skills for a career in tech.</p>
  <p>This page is being served from inside a container.</p>
</body>
</html>

Requirements checklist:

Requirement	Where
My name	<h2>
A welcome heading	<h1>
A short sentence about myself	first <p>
At least one emoji	🐳 and 😊

### Why index.html? Web servers like Apache automatically look for a file named index.html when someone visits a site. That's why the file must have exactly that name.

<img width="1734" height="927" alt="Screenshot 2026-12-01 214545" src="https://github.com/user-attachments/assets/10a157d6-acf5-425a-9d3f-821ff08e11fc" />


### Project folder

## Task 3: Create the Dockerfile
bash
nano Dockerfile

The name must be exactly Dockerfile (capital D, no extension). It must sit in the same folder as index.html.

Dockerfile:

dockerfile
FROM httpd:2.4
COPY index.html /usr/local/apache2/htdocs/index.html
What does the FROM instruction do?

FROM selects the existing image my image is built on top of. Here, httpd:2.4 is the official Apache web server image from Docker Hub. Apache is already installed and configured in it, so I don't have to install it myself. Every Dockerfile starts with FROM. (On Day 1, hello-world was someone else's finished image. Now I'm building on top of one.)

###  What does the COPY instruction do?

COPY takes a file from my computer (the build context folder) and places it inside the image at the path I give it.

COPY  index.html   /usr/local/apache2/htdocs/index.html
      ↑ source     ↑ destination (a path INSIDE the image)
How does Docker know where Apache serves website files from?

It doesn't. Docker has no idea. The knowledge lives inside the httpd image: its creators configured Apache to serve files from /usr/local/apache2/htdocs/ and documented this on Docker Hub. I use the destination path in COPY to put my file in that folder, where Apache is already looking. Because the file is named index.html, Apache serves it automatically.

This doesn't come from my operating system. The container has its own isolated filesystem.

## Task 4: Build the Docker Image
bash
docker build -t fahma-website .
Part	Meaning
docker build	build an image from a Dockerfile
-t fahma-website	tag (name) the image; names must be lowercase
.	the build context: the current folder (don't forget the dot!)
What actually happens when I run this?
Docker reads my Dockerfile.
It downloads the httpd:2.4 base image from Docker Hub (only the first time; it is cached afterwards).
It copies my index.html into the image.
It saves the finished result as a new image named fahma-website.

Verify the image exists:

bash
docker images

<img width="1734" height="927" alt="Screenshot 2026-12-01 220243" src="https://github.com/user-attachments/assets/ca15cfba-50e1-4f5c-b013-eb745160c66b" />


Docker images

## Task 5: Run the Container
bash
docker run -d -p 8080:80 --name fahma-container fahma-website
Part	Meaning
docker run	create a container from an image and start it
-d	detached: run in the background so my terminal stays free
-p 8080:80	map HOST_PORT:CONTAINER_PORT
--name fahma-container	a name I choose (otherwise Docker invents a random one)
fahma-website	the image to start from
Understanding port mapping: -p 8080:80

A container is like a sealed box. Apache inside listens on port 80, but that port belongs to the container's own private network, so my browser outside can't reach it. Container ports are not exposed to my computer by default.

Think of my computer as an apartment building and ports as apartment numbers. -p 8080:80 is a forwarding rule:

"Anyone who knocks on port 8080 on my computer, send them through to port 80 inside the container."

-p  8080  :  80
     ↑        ↑
  my PC     inside the
  (browser   container
  uses this) (Apache listens here)
The left number is the door on my computer. This is the one I type in the browser.
The right number is where Apache listens inside the container (fixed at 80).
Swapping them (-p 80:8080) would forward to a port where nothing is listening.
Example: -p 9000:80 means I visit http://localhost:9000.

Confirm it's running:

bash
docker ps

I should see fahma-container with status Up and 0.0.0.0:8080->80/tcp in the ports column.

<img width="1734" height="927" alt="Screenshot 2026-12-01 221315" src="https://github.com/user-attachments/assets/35889bf7-82fc-4bbe-8b80-224197bf49c3" />


Docker ps

## Task 6: View in the Browser

Open http://localhost:8080 in a browser.

My page loaded, which means Apache received the request inside the container and answered with my index.html. The whole chain worked:

Dockerfile → image → container → port mapping → Apache → browser

<img width="1920" height="1008" alt="Screenshot 2026-12-01 221423" src="https://github.com/user-attachments/assets/0b4be3d3-a6d3-461a-86ba-48d5fc8e4d3f" />


Webpage in browser

Can I determine...?

Each question has a command that proves the answer:

Question	How I checked	Result
Is my container actually running?	docker ps shows status Up	✅
Does my image exist?	docker images lists fahma-website	✅
Did I map the ports correctly?	docker ps shows 0.0.0.0:8080->80/tcp	✅
Is my HTML file inside the image?	docker exec fahma-container cat /usr/local/apache2/htdocs/index.html prints my HTML	✅


Four checks

## Task 7: Leave No Zombies (Cleanup)

Done last, because it removes the evidence.

bash
docker stop fahma-container      # 1. stop the running container
docker rm fahma-container        # 2. remove the container
docker rmi fahma-website         # 3. remove the custom image
docker ps -a                     # 4. verify: no containers left
docker images                    # 4. verify: my image is gone

###Why the order matters: an image can't be removed while a container (even a stopped one) still uses it, so the container goes first.

<img width="1734" height="927" alt="Screenshot 2026-12-01 223343" src="https://github.com/user-attachments/assets/cda937c7-2705-4d6c-b4fc-bc3094a503ac" />


Clean environment

Reflection
What happens if you change your HTML file after building the image?

I tested this practically:

With the container running, I edited index.html (changed the heading text) and saved it.
I refreshed http://localhost:8080.
Observation: the page did not change. 
I rebuilt and restarted:
bash
docker build -t fahma-website .
docker rm -f fahma-container
docker run -d -p 8080:80 --name fahma-container fahma-website
After refreshing, the new text appeared.

Conclusion: the image holds a copy of index.html from build time. Editing the file on my computer doesn't change the image or the running container. I have to rebuild the image and start a new container from it.

Which part of today's challenge was the most difficult?

Getting Docker to work from my terminal on Windows with WSL. I hit three errors in a row, and each pointed to a different problem:

failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine: Docker Desktop's engine wasn't running. Fix: start Docker Desktop and wait for "Engine running".
The command 'docker' could not be found in this WSL 2 distro: my Ubuntu terminal wasn't connected to Docker Desktop. Fix: Docker Desktop → Settings → Resources → WSL Integration → enable my Ubuntu distro → Apply & restart, then open a new terminal.
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock: my Linux user wasn't allowed to use Docker. Fix: sudo docker ..., or add myself to the docker group with sudo usermod -aG docker $USER and reopen the terminal.

The lesson: read the error message carefully, because the error text changing means I made progress. Each error was a different layer (engine → integration → permissions), and the Dockerfile itself was never the problem.

Mistakes I Made and What I Learned
What I first thought	The correct understanding
COPY copies something into index.html	COPY takes my file index.html from my computer and puts it inside the image at the destination path
FROM "gets it from the Apache server"	FROM picks the base image my image is built on top of (httpd:2.4), downloaded from Docker Hub if needed
Docker finds Apache's folder "in my operating system"	The folder lives inside the httpd image. Docker doesn't know it; I tell it with the COPY destination
The website is "put in" the container	The website is in the image. The container is that image running. One image can start many containers
With -p 9000:80 I'd still visit port 80	I'd visit http://localhost:9000. The left number is the one my browser uses
The browser can't reach the container because it "wasn't shown the direction"	Container ports are not exposed by default (isolation). -p creates the forwarding rule
Troubleshooting Log
Error	Cause	Fix
failed to connect to the docker API at npipe:...	Docker Desktop engine not running	Start Docker Desktop, wait for "Engine running"
'docker' could not be found in this WSL 2 distro	WSL integration off	Enable it in Docker Desktop settings, restart, open a new terminal
permission denied ... /var/run/docker.sock	User not in the docker group	Use sudo, or sudo usermod -aG docker $USER and reopen the terminal
port is already allocated	Another program uses 8080	Use another host port, e.g. -p 8081:80
container name is already in use	Old container still exists	docker rm -f fahma-container
Command Cheat Sheet
Command	What it does
docker build -t NAME .	Build an image from the Dockerfile in this folder
docker images	List images
docker run -d -p HOST:CONTAINER --name NAME IMAGE	Start a container in the background with port mapping
docker ps	List running containers
docker ps -a	List all containers, including stopped ones
docker logs NAME	Show a container's output (for debugging)
docker exec NAME COMMAND	Run a command inside a running container
docker stop NAME	Stop a container
docker rm NAME	Remove a container
docker rmi NAME	Remove an image
 ## Summary 

A Docker **image** is a read-only template built from a Dockerfile, the text recipe Docker needs because it has no other instructions. A container is a running instance of an image, and one image can start many containers. My Dockerfile uses FROM httpd:2.4 to build on the official Apache image and COPY to place my index.html in /usr/local/apache2/htdocs/, where Apache serves files. I built the image with docker build -t fahma-website . and ran it with docker run -d -p 8080:80. The -p flag forwards my computer's port 8080 to Apache's port 80 inside the isolated container, so localhost:8080 shows my page. If I change the HTML after building, nothing changes until I rebuild, because the image holds a copy from build time.
