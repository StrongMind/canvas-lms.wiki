Requirements -

// clone the canvas-docker repository recursively. This will include the sub-modules \n
git clone --recursive git@github.com:StrongMind/canvas-docker.git

// add user to docker group \n
sudo usermod -aG docker <user>


Setup -

// run the following commands within the canvas-docker directory \n
make deps dev


Running Environment -

// start both the web and worker docker instances \n
make dev-up

// optional to follow logs of both containers \n
make dev-logs

Verifying -

// navigate to localhost website \n
https://localhost.com:3000
