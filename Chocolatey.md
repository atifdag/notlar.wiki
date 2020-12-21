Chocolatey, Windows için bir uygulama paket yöneticisidir. MacOS ve Linux'taki dpkg, apt-get, homebrew gibi. Administrator yetkisiyle PowerShell komut satırından https://chocolatey.org adresinde yer alan paketlerin kurma, güncelleme ve kaldırma işlemleri kolaylıkla yapılabilir. 
Aşağıdaki komutlar PowerShell üzerinden Administrator yetkisi ile çalıştırılır:

# Chocolatey Kurulumu

`Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))`

# Ortam Değişkenlerini Yenileme

`refreshenv`

# Onay Sorularını Devre Dışı Bırakma

`choco feature enable -n=allowGlobalConfirmation`

# Paketlerin Kurulması

Kurulmak istenilen uygulamaların PowerShell komutları aşağıdadır:

## Standart Kullanıcılar İçin

`choco install 7zip adobereader googlechrome microsoft-edge vlc`

## Geliştiriciler İçin

### IDE’ler, Araçlar

`choco install firefox-dev git github-desktop nodejs notepadplusplus putty pgadmin4 postman powershell-core putty redis-64 resharper sql-server-management-studio urlrewrite visualstudio2019enterprise vscode-icons vscode-intellicode vscode-powershell vscode-tslint webdeploy winscp`

### Programlama

`choco install dotnet-sdk dotnet-aspnetruntime dotnet-desktopruntime vscode-csharp`

`choco install golang vscode-go`

`choco install php php-manager`

`choco install android-sdk gradle jdk8 `

`choco install python vscode-python`

### Veritabanı

`choco install postgresql `

`choco install sql-server-2019`

`choco install sql-server-express`

`choco install mysql`

`choco install mongodb`

### Tümü

`choco install 7zip adobereader android-sdk dotnet-aspnetruntime dotnet-desktopruntime dotnet-sdk firefox-dev git github-desktop golang googlechrome gradle jdk8 microsoft-edge mongodb mysql nodejs notepadplusplus pgadmin4 php php-manager postgresql postman powershell-core putty putty python redis-64 resharper sql-server-2019 sql-server-management-studio urlrewrite visualstudio2019enterprise vlc vscode-csharp vscode-go vscode-icons vscode-intellicode vscode-powershell vscode-python vscode-tslint webdeploy winscp `

# Tüm Paketlerin Güncellenmesi

`choco upgrade all`