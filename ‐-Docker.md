# - Docker

### Instalation Docker en linux 

- Install packages to allow apt to use a repository over HTTPS:
  `sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`
- Add Docker’s official GPG key:
  `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`
- Set up the stable Docker repository:
  `echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`
- Update the apt package index again:
  `sudo apt-get update`
- install Docker
  `sudo apt-get install docker-ce docker-ce-cli containerd.io`

### Installation Steps

1. **Clone Repo:**
   `git clone https://github.com/HichamElquagh/AlloMedia_Auth_JWT.git`

2. **Download Docker:**
   `sudo apt-get update`
   `sudo apt-get install docker-ce docker-ce-cli containerd.io`

3. **Verify Installation:**
   `docker --version`

4. **Build and Run the Docker Container:**
   `docker build -t alomedia-auth-jwt .`
   `docker-composer up`

