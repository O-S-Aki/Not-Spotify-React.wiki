# You haven't heard of docker! It's 2025! 

POV: You before reading this *unofficial* doc

![Alt Text](https://media1.tenor.com/m/bHAAW4aAvqoAAAAd/patrick-star-spongebob.gif)

## Enough with the jokes let rock on (pardon the pun)!

> [!NOTE]
> Install Docker Desktop [here](https://docs.docker.com/desktop/setup/install/windows-install/)

Docker is a containerisation tool; this simple means we take code and put it in a self managed container. This container has all the instruction on how to run the code. Docker has alot of lingo to get used to such as: containers, images, volumes etc.
Lets define some:

**Containers** - Imagine mini computers (VMs) that run on your machine, that run your code

**Images** - The code you want to run, including the instructions on how to run it

**Volumes** - A persistent storage (It does disappear after your code stops running)

### Here are some examples:
<img width="1301" alt="Screenshot 2025-02-27 at 20 49 27" src="https://github.com/user-attachments/assets/c55bac3f-8057-489f-a452-474c283abc1f" />

Here we can see two containers under the group 'RecipeBook' (my personal project)

We have one container called Server which we see runs an image 'recipebook-server'. You can also see we have another called db-1 which runs an official 'postgres' image

The important things to note here: 
1. Each container has a separate image and container but belongs to the same project
2. I have specified the container name and the image
3. The localhost ports are also specified 5432:5432 and 5000:5000 respectively (the way port work is a range <portRangeStart>:<portRangeEnd>)
4. The first image is my personal image, the second is an official postgres image


## Your Example React App
For a simple react app your container will include:
- The source code (your react app)
- Instructions on how to run the code (A Dockerfile)

Thats it!

Now think what do you need to do to run your code?
1. First we must have node & npm 
2. We must have our source code
3. We must install all the libraries we need
4. We need to run the command

Images are made using Dockerfiles which is where all our instructions go on how to run the code. Lets make one together!
First create the file 'Dockerfile' in the same dir as the code you want to deploy for out basic app its in the root 

<img width="168" alt="Screenshot 2025-02-27 at 20 58 46" src="https://github.com/user-attachments/assets/a937e6b8-d510-4a2c-854e-dc18f1daabeb" />

Here we can see out new Dockerfile is made. Now lets add some instructions

First thing we do is add a base image. We add a template/base image as we dont want to install every single thing from scratch. What we need is a node image, to find one is easy! Docker has a list of all the images on their website lets go [see](https://hub.docker.com/search?badges=official). We want a node based image luckily they create official images

<img width="1707" alt="Screenshot 2025-02-27 at 21 04 13" src="https://github.com/user-attachments/assets/50535ff2-240e-45ac-9245-995108ff27b8" />

What we need is a 'tag' which specifies which version of node we want, in our case it doesn't matter so we will go with node:latest. Now we have a base image lets add it to our Dockerfile

<img width="409" alt="Screenshot 2025-02-27 at 21 05 54" src="https://github.com/user-attachments/assets/c440eebe-c32e-4f03-a9b8-b420a81b6248" />

As you can see we are now building our image from node:latest

Next we need to create a folder in Docker for where we want out code to go. This is called the 'WORKDIR'

<img width="261" alt="Screenshot 2025-02-27 at 21 09 19" src="https://github.com/user-attachments/assets/422232d0-a037-4893-9aa4-2f583ea938de" />

Here we have created the folder and copied our package.json and package-lock.json file over. These files hold our dependencies which we will install first

Now we can install the dependencies using `npm install`

<img width="252" alt="Screenshot 2025-02-27 at 21 10 25" src="https://github.com/user-attachments/assets/71fb1b09-4d07-4ee7-b499-90e51c3eccbb" />

Here we use the keyword `RUN` to specify a terminal command

Now we can copy over the rest of the files using COPY. The syntax for copy is: `COPY <your_code_location> <new_docker_code_location>`

<img width="249" alt="Screenshot 2025-02-27 at 21 15 41" src="https://github.com/user-attachments/assets/909f5f3a-6538-499e-a266-b19a407d3831" />

The copy takes all the code from our current folder and moves it all into the current location in Docker (the `WORKDIR` above)

Notice we also added a `EXPOSE` function which lets docker know which port we want to run (the default for 'vite' is 5173)

Now all we need is a the command to run the code: `npm run dev` (we will use dev this time)


> Because I'm using vite I need to specify that we want to run it on 0.0.0.0 (localhost), you probably wont have to
<img width="543" alt="Screenshot 2025-02-27 at 21 39 46" src="https://github.com/user-attachments/assets/6a991103-cc35-4046-a9b7-9749aedd3402" />

Notice this time we used `CMD` this is because it marks the default command to run (usually the last command)

That's it! Its actually pretty simple, now we can deploy it.

---

### Deploying it

First we need to build the image:

`docker build . -t 'vite-app'` - `.` is the location of the Dockerfile & `-t` is the name we want to give this image

Now when we go to the images tab in docker we can see our new image
<img width="1403" alt="Screenshot 2025-02-27 at 21 22 15" src="https://github.com/user-attachments/assets/043e25fc-aaff-426a-b685-131addc91392" />

To run the image in a container is simple 

`docker run -p 5173:5173 -d vite-app`

<img width="612" alt="Screenshot 2025-02-27 at 21 32 11" src="https://github.com/user-attachments/assets/11bb17b8-b52b-42b2-9b26-241a7e3a60d9" />

We can see our image running in the new container and access the website using the port

<img width="1260" alt="Screenshot 2025-02-27 at 21 33 58" src="https://github.com/user-attachments/assets/398115d6-2654-474c-a15c-de0c6bc4442f" />

## End Results 🎊 

<img width="1720" alt="Screenshot 2025-02-27 at 21 42 14" src="https://github.com/user-attachments/assets/d7870c1d-7ed3-4d39-b5b1-bbd3936be467" />




