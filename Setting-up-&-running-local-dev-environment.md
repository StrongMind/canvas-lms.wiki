Requirements -

// clone the canvas-docker repository recursively. This will include the sub-modules
git clone --recursive git@github.com:StrongMind/canvas-docker.git

// add user to docker group
sudo usermod -aG docker <user>


Setup -

// run the following commands within the canvas-docker directory
make deps dev


Running Environment -

// start both the web and worker docker instances
make dev-up

// optional to follow logs of both containers
make dev-logs

Verifying -

// navigate to localhost website
https://localhost.com:3000
