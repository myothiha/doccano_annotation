## Setting Up Doccano on DigitalOcean Droplet with Docker Compose

Follow these steps to deploy Doccano using Docker Compose on a DigitalOcean Droplet:

### 1. Create a DigitalOcean Droplet
- Choose Ubuntu (latest LTS) as the OS.
- Select your preferred size and region.

### 2. Connect to Your Droplet
```sh
ssh root@your_droplet_ip
```

### Optionally Create a non-root sudo user.
```sh
adduser deploy
usermod -aG sudo deploy
su - deploy
```

### 3. Install Docker and Docker Compose
```sh
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo apt install docker-compose -y
```

### 4. Open the firewall (if UFW is enabled)
```sh
sudo ufw allow OpenSSH
sudo ufw allow 8000/tcp
sudo ufw status
```

### 5. Configure Docker Compose
Create a `docker-compose.yml` file in your project directory with the following content:

```yaml
services:
  doccano:
    image: doccano/doccano:latest
    environment:
      - ADMIN_USERNAME=admin
      - ADMIN_EMAIL=admin@example.com
      - ADMIN_PASSWORD=admin123
    container_name: doccano
    ports:
      - "8000:8000"
    volumes:
      - doccano-data:/data
    restart: unless-stopped

volumes:
  doccano-data:
```

### 6. Start Doccano
```sh
sudo docker-compose up -d
```

### 7. Access Doccano
 
 Open your browser and go to `http://your_droplet_ip:8000`.
 
 ### 7.1. Check Doccano Logs
 To view the logs for the Doccano service, run:
 ```sh
 sudo docker-compose logs doccano
 ```
 For real-time logs, use:
 ```sh
 sudo docker-compose logs -f doccano
 ```


### 8. Create Admin User
```sh
sudo docker-compose exec web python manage.py createsuperuser
```

### 8. Access Admin Panel
 Open your browser and go to `http://your_droplet_ip:8000/admin/login`.

### 9. (Optional) Set Up Firewall
- Allow only necessary ports (e.g., 22 for SSH, 8000 for Doccano).
# doccano_annotation
Setup Doccano Annotation for your case.
