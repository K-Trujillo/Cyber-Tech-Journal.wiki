# Docker Lamp Stack
## Lab Description:
In this lab, we used Terraform to create a new Windows Server.

## Useful Commands
- `terraform init`
- `terraform plan -var ["VARS=VAR"]`
- `terraform apply -var ["VARS=VAR"]`
- `terraform destroy -var ["VARS=VAR"]`

## Screenshots:
- After running the HCL, the active Docker containers were created successfully.
<img width="1258" height="468" alt="deliverable1" src="https://github.com/user-attachments/assets/2538fcb6-49f2-4ed9-b370-b440e1d4cc99" />

- The terraform.tfvars file, used for scaling containers. The first shows the variable to create one container, while the other shows how to create 10 using variables.
<img width="190" height="60" alt="deliverable2" src="https://github.com/user-attachments/assets/6237c9d5-93d5-4491-a0f1-06ef0e864b1c" />
<img width="195" height="66" alt="deliverable3" src="https://github.com/user-attachments/assets/bf0b170c-bd53-40cf-a25c-2518211a1dca" />

- Below shows 10 containers being created after running the Terraform HCL script for Docker.
<img width="1279" height="726" alt="deliverable4" src="https://github.com/user-attachments/assets/6d0ef088-4d17-4f5e-8596-96e9cf1694f1" />

- After scaling back on the amount of containers, Terraform will remove the excess containers when the command is run again.
<img width="987" height="933" alt="deliverable5" src="https://github.com/user-attachments/assets/70b602e0-6e92-4985-ba17-34430422c6df" />


#### HCL Script
main.tf
```hcl
# Terraform init
terraform {
 required_providers {
  docker = {
   source = "kreuzwerker/docker"
   version = "~> 3.0"
  }
 }
}

provider "docker" {
 host = "unix:///var/run/docker.sock"
}

# Los Resources
resource "docker_network" "lamp_network" {
 name = "${var.student_name}-lamp-network"
 driver = "bridge"
}

resource "docker_volume" "db_data" {
 name = "${var.student_name}-db-data"
}

resource "docker_image" "mysql" {
 name = "mysql:8.0"
}

# Container
resource "docker_container" "db" {
  name  = "${var.student_name}-db"
  image = docker_image.mysql.image_id

  env = [
    "DB_HOST=${var.student_name}-db",   # jsmith-db or mgarcia-db
    "DB_USER=${var.mysql_user}",
    "DB_PASSWORD=${var.mysql_password}",
    "DB_NAME=${var.mysql_database}",
  ]

  volumes {
    volume_name    = docker_volume.db_data.name
    container_path = "/var/lib/mysql"
  }

  volumes {
    host_path      = abspath("${path.module}/db/init.sql")
    container_path = "/docker-entrypoint-initdb.d/init.sql"
  }

  networks_advanced {
    name = docker_network.lamp_network.name
  }
}

# Image
resource "docker_image" "web" {
 name = "${var.student_name}-lamp-web:latest"
 build {
  context = abspath("${path.module}/php")
  dockerfile = "Dockerfile"
 }
}

# Web
resource "docker_container" "web" {
  count = var.web_count

  name  = "${var.student_name}-web-${count.index}"
  image = docker_image.web.image_id

  ports {
    internal = 80
    external = var.web_port + count.index
  }

  volumes {
    host_path      = abspath("${path.module}/php/src")
    container_path = "/var/www/html"
  }

  env = [
    "DB_HOST=${var.student_name}-db",
    "DB_USER=${var.mysql_user}",
    "DB_PASSWORD=${var.mysql_password}",
    "DB_NAME=${var.mysql_database}",
  ]

  networks_advanced {
    name = docker_network.lamp_network.name
  }

  depends_on = [docker_container.db]
}
```

#### DB
```sql
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO users (name) VALUES ('Alice'), ('Bob');
```

#### Docker File
```Docker
FROM php:8.2-apache

# Install PHP extensions for MySQL connectivity
RUN docker-php-ext-install pdo_mysql mysqli

# Copy application code into the web root
COPY src/ /var/www/html/

# Set correct ownership for Apache
RUN chown -R www-data:www-data /var/www/html
```

#### PHP
```php
<?php
$host = getenv('DB_HOST');
$user = getenv('DB_USER');
$pass = getenv('DB_PASSWORD');
$db   = getenv('DB_NAME');

try {
    $pdo = new PDO("mysql:host=$host;dbname=$db", $user, $pass);
    echo "Connected to MySQL successfully!<br>";

    $stmt = $pdo->query("SELECT NOW() as db_time");
    $row = $stmt->fetch();
    echo "Current DB time: " . $row['db_time'];
} catch (PDOException $e) {
    die("Connection failed: " . $e->getMessage());
}
?>
```

## Reflection
This lab proved easier compared to the last lab. While I still had to troubleshoot some HCL formatting issues, they weren't as egregious as the prior lab. I was able to work through them and properly scale a Docker container to an enterprise level. I am looking forward to continuing to scale further labs and see how many can be created through Terraform. I wonder if it's possible to create one thousand Docker containers with the current infrastructure the lab offers.

## Repository
Repo - https://github.com/K-Trujillo/sys350/tree/master/DOCKER/lamp-stack