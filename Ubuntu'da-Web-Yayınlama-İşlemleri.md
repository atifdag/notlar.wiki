# Nginx Kurulması

`apt install nginx`

# Alan Adları İçin Klasörlerin ve Giriş Dosyalarının Oluşturulması

`mkdir /var/www/mydomain.com`

`mkdir /var/www/mydomain.com/www`

`echo "www.mydomain.com ok" > /var/www/mydomain.com/www/index.html`

`mkdir /var/www/mydomain.com/api`

`mkdir /var/www/mydomain.com/admin`

`echo "admin.mydomain.com ok" > /var/www/mydomain.com/admin/index.html`

# Nginx Üzerinde Alan Adlarının Ayarlanması

`touch /etc/nginx/sites-enabled/mydomain.com.conf`

# /etc/nginx/sites-enabled/mydomain.com.conf İçeriği



server {

	server_name mydomain.com;

	listen 80;

	return 301 http://www.mydomain.com$request_uri;

}

server {

	server_name www.mydomain.com;

	listen 80;

	listen [::]:80;

	root /var/www/mydomain.com/www;

	index index.html;

	location / {

		try_files $uri $uri/ /index.html;

	}

}

server {

	server_name admin.mydomain.com;

	listen 80;

	listen [::]:80;

	root /var/www/mydomain.com/admin;

	index index.html;

	location / {

		try_files $uri $uri/ /index.html;

	}

}

server {

	server_name api.mydomain.com;

	location / {

		proxy_pass https://localhost:5001;

	}

}

# Nginx’in Yeniden Başlatılması

`service nginx restart`

# .NET Kurulması

`wget https://packages.microsoft.com/config/ubuntu/20.10/packages-microsoft-prod.deb -O packages-microsoft-prod.deb`

`sudo dpkg -i packages-microsoft-prod.deb`

`sudo apt update -y`

`sudo apt install -y apt-transport-https`

`sudo apt update -y`

`sudo apt install -y dotnet-sdk-5.0`

# Test Api Projesi

`dotnet new webapi -o testapi`

`dotnet publish testapi -c release -r linux-x64 --self-contained false`

`cp -R testapi/bin/release/net5.0/linux-x64/publish/. /var/www/mydomain.com/api`

# Kestrel Servisi

`touch /etc/systemd/system/api.mydomain.com.service`

# /etc/systemd/system/api.mydomain.com.service İçeriği

[Unit]

Description=mydomain

[Service]

WorkingDirectory=/var/www/mydomain.com/api

ExecStart=/usr/bin/dotnet /var/www/mydomain.com/api/testapi.dll

Restart=always

RestartSec=10

SyslogIdentifier=mydomain

Environment=ASPNETCORE_ENVIRONMENT=Production

[Install]

WantedBy=multi-user.target

# Kestrel Servisinin Kurulması

`systemctl enable api.mydomain.com.service`

`systemctl start api.mydomain.com.service`

`service nginx restart`