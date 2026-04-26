# Jenkins on DigitalOcean Setup

## 1. Create an Ubuntu Server on DigitalOcean
- Sign up or log in to DigitalOcean account.
- Create a new Droplet
- Set up SSH keys

## 2. Connect to Server
```sh
ssh root@<my_droplet_ip>
```

## 3. Install Docker
```sh
sudo apt update
sudo apt install -y docker.io docker-compose
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
```
Log out and back in to apply Docker group changes.

## 4. Prepare the Jenkins Docker Compose File

On your server, create a file named `docker-compose.yml` and copy the following content into it:

```yaml
version: '3.8'
services:
  jenkins-server:
    image: jenkins/jenkins:lts
    container_name: jenkins-server
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
    restart: unless-stopped
volumes:
  jenkins_home:
```

You can also use this file on your local machine to deploy and start Jenkins in a Docker container. If you do, Jenkins will be accessible at `http://localhost:8080`.

## 5. Run Jenkins as a Docker Container
You can use the provided `docker-compose.yml`:

```sh
docker-compose up -d
```

Jenkins will be available at `http://<your_droplet_ip>:8080`.

## 6. Initialize Jenkins
- Get the initial admin password:
  ```sh
  docker exec jenkins-server cat /var/jenkins_home/secrets/initialAdminPassword
  ```
- Open Jenkins in your browser and complete the setup wizard.

---


