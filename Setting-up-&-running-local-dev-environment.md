**Requirements**

// clone the canvas-docker repository recursively. This will include the sub-modules <br/>
git clone --recursive git@github.com:StrongMind/canvas-docker.git

// add user to docker group <br/>
sudo usermod -aG docker <user>


**Setup**

// run the following commands within the canvas-docker directory \<br/>
make deps dev


**Running Environment**

// start both the web and worker docker instances <br/>
make dev-up

// optional to follow logs of both containers <br/>
make dev-logs

**Verifying**

// navigate to localhost website <br/>
https://localhost.com:3000
