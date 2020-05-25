# Building the Backend

Before you do anything, make sure you have:
1. Downloaded the docker app
2. Got the docker daemon to run

## For Production/Deployment

**Please note, these commands currently do not work. Our Beta release code has been scrapped and we're redoing this.**

1. `docker build . -t rakan`
2. `docker run --rm -it -p "8000:80" rakan`
3. Check the API is running in the browser at http://localhost:8000
4. [Launch the frontend](https://github.com/project-rakan/xayah)

## For Development/Testing
Backend is built using 3 simple steps. In short, the commands you want are:

1. `docker build . -t rakan`
2. `docker run --rm -it -v "/repo/directory:/home/project" -p "8000:80" rakan`
3. execute instructions in the container

### 1. Build the developer docker image
Open the terminal to the base of the repo and run the following command: `docker build . -t rakan`.
This will take a while.

### 2. Work in the developer docker image
Once the build has completed, run:

- Windows: `docker run --rm -it -v "${PWD}:/home/project" -p "8000:80" rakan`
- Macs: `docker run --rm -it -v "$PWD:/home/project" -p "8000:80" rakan`

Type in `ls` and verify that you see your files and the files `a.YOU ARE NOT MOUNTING YOUR DEVELOPMENT DRIVE.YOU ARE IN PRODUCTION MODE` and `z.YOU ARE NOT MOUNTING YOUR DEVELOPMENT DRIVE.YOU ARE IN PRODUCTION MODE` do NOT exist.

### 3. Use the makefile provided to build

The following commands using `make` are available:

- `make pip`: pip install everything for python
- `make build`: build everything, from python to C++
- `make cmake`: build ONLY the C++ project using cmake
- `make clean`: remove all unnecessary binaries (run this before you commit)
- `make docs`: start the documentation server and observe it in `localhost:8000` in your browser.
- `make tests`: run all python tests
