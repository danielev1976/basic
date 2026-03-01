./mvnw clean package -DskipTests

ssh root@your-server-ip

apt update && apt install -y openjdk-21-jdk

nano /etc/systemd/system/springapp.service

[Unit]
Description=Basic Spring Boot Application
After=network.target

[Service]
User=root
ExecStart=/usr/bin/java -jar /opt/your-repo/target/basic.jar
SuccessExitStatus=143
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target

systemctl daemon-reload
systemctl enable basic
systemctl start basic

systemctl status basic
