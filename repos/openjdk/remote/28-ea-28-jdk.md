## `openjdk:28-ea-28-jdk`

```console
$ docker pull openjdk@sha256:f64bd2003350c7ab147c5b31e055962d4703f76f5370e3089a27ac8b18d905ef
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-28-jdk` - linux; amd64

```console
$ docker pull openjdk@sha256:d6160324f4be850cd0fd3c521b30123cd8a6346a1598c3603a4aaec84d8a66f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322052234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3507a0df61bdd24fcdc1a5b5d1f4c7c4496b08c0e2f02a41e2d5b7cd900f8f14`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:30 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:30 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:53 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:04 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 14 Dec 2026 22:10:04 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:10:04 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:10:04 GMT
ENV JAVA_VERSION=28-ea+28
# Mon, 14 Dec 2026 22:10:04 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:10:04 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0bd7b6466723e6a788be5c59fbd0a8c6559c0ce577b80ade61c8d245e3b2553f`  
		Last Modified: Mon, 14 Dec 2026 21:42:41 GMT  
		Size: 37.7 MB (37670539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa56cff56f91d9b37df47688412b771140838ad38427ef6b38b6a550e6932817`  
		Last Modified: Mon, 14 Dec 2026 22:10:28 GMT  
		Size: 39.7 MB (39717449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2413120a44654afd7bcc5893bc7ba87bf03bcf9b9c58317a66c050a7205eaa4e`  
		Last Modified: Mon, 14 Dec 2026 22:10:31 GMT  
		Size: 244.7 MB (244664246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:821c74eb99e7e3735183bcfc5fef7102f87d682d8f11183c005c8886576c4187
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8db13c330222f80454883b4ceace0f01274d242f5bef5e48952387abe1aace47`

```dockerfile
```

-	Layers:
	-	`sha256:e5129cfbb504f20fa025ec9a628b082e8698389f9a2844ef94f4944bfb85d6a2`  
		Last Modified: Mon, 14 Dec 2026 22:10:26 GMT  
		Size: 2.4 MB (2378726 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c234e0431c7414c43451e4ea35a092002d93dc9322eaeaf4f97e4afd85bc234a`  
		Last Modified: Mon, 14 Dec 2026 22:10:26 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-28-jdk` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:bcf330800ef5c158f93a48141d80deb67db0446c78ee2cfae1299611ff69155d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318601920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1a31dfbefb8e7d052c0ec4670ebbac63ecf2747f082bb49ef8b740a366373c1`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:37:46 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:37:46 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:14 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:28 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 14 Dec 2026 22:10:28 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:10:28 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:10:28 GMT
ENV JAVA_VERSION=28-ea+28
# Mon, 14 Dec 2026 22:10:28 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:10:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9bc4e977147c937f2dade90238abaa95c7eb9dc4003f7c5bdace1243d9fe6d1c`  
		Last Modified: Mon, 14 Dec 2026 21:37:56 GMT  
		Size: 36.1 MB (36132588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94af5b71e44cc25c63a4f81d6e3356bad583273966a9bc5060523ffcab0a8820`  
		Last Modified: Mon, 14 Dec 2026 22:10:54 GMT  
		Size: 39.8 MB (39775847 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a7dd9aa645eb5fc54b20f2d5e73b0aabdd71869581acfa51e283de1dd4c86e`  
		Last Modified: Mon, 14 Dec 2026 22:11:02 GMT  
		Size: 242.7 MB (242693485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:0cde374b42fa0b3fe67e0f10d122767c26fe98413cb8e40be756c974365c2abb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67d1c591da3b77f03b5deafbb9561c3b26ef24f7a3f03b23c53a399c1a2e0c8e`

```dockerfile
```

-	Layers:
	-	`sha256:7ba946d321f594381670de444d74f9bf8423fb1f364930531f8064d1833c51c0`  
		Last Modified: Mon, 14 Dec 2026 22:10:53 GMT  
		Size: 2.4 MB (2378254 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:18a06314ba79fd0024bdc0b1b3ceed3fd10f4dc9cae4800bffbd500c30a521e8`  
		Last Modified: Mon, 14 Dec 2026 22:10:52 GMT  
		Size: 18.7 KB (18678 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-28-jdk` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:66de26489ec8e7ac5dc5d6a15697b16f697128720d1236865b930d9453cc076a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659823823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:caddf0c74a0dcb1e4ba4845c0c155f3da35802ae69e6c7ec84c720b9e14a8d20`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 23:50:25 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 23:51:51 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:51:52 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 11 Dec 2026 23:52:02 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:05 GMT
ENV JAVA_VERSION=28-ea+28
# Fri, 11 Dec 2026 23:52:06 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_windows-x64_bin.zip
# Fri, 11 Dec 2026 23:52:07 GMT
ENV JAVA_SHA256=7d7bac0f72727ded09039184d3947c6300d7f8a3cc2b03341d53cd91e9ca6700
# Fri, 11 Dec 2026 23:52:55 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:55 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afaa0cf733bbf0f56db97f47c2740231c9f99d7656a0032313ea07650747bc3d`  
		Last Modified: Thu, 10 Dec 2026 19:04:04 GMT  
		Size: 894.8 MB (894809857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cded325e8e1120eb6fa453d4fc1e1474a9a3cfe6aa8b9b5e679ec6c32e9e84ec`  
		Last Modified: Fri, 11 Dec 2026 23:53:02 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c8ae972673aaf7c4917a0bbf61651d64ba4b16c1b5565a27fa74d2cde86f919a`  
		Last Modified: Fri, 11 Dec 2026 23:53:02 GMT  
		Size: 359.9 KB (359914 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e7baf8bd8809fac48c93e11c693be722697d168967dff70d0b8c1f93556db136`  
		Last Modified: Fri, 11 Dec 2026 23:53:02 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f398f91c603151070d038d768f76aa17ba08228e1298db60c9af0f7e9f28913`  
		Last Modified: Fri, 11 Dec 2026 23:53:02 GMT  
		Size: 342.3 KB (342252 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b86b2447940bac767671bfe777dc69a50c7c6c8984178c4bdc9bc612377594be`  
		Last Modified: Fri, 11 Dec 2026 23:53:00 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1f75a088e4795b416b832cd26799fe3c6a51b69a4d56d0a2dfc7390003d9b148`  
		Last Modified: Fri, 11 Dec 2026 23:53:00 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dcfe83a26847cdd1bcfaf70c7f8ed02a7dd79311e3081440a472fdc9f8a2764c`  
		Last Modified: Fri, 11 Dec 2026 23:53:00 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5b1daa92b915194754fa45deafe0c42ebb2728282e72736fc667b2c33a9994eb`  
		Last Modified: Fri, 11 Dec 2026 23:53:15 GMT  
		Size: 241.2 MB (241244659 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fecd4db40d011fcfeebcdc6d54af7cbf8bc642cc7e791be66a2e1b013128605f`  
		Last Modified: Fri, 11 Dec 2026 23:53:00 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-28-jdk` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:fd2f1a805982ac77fed7f81f06c428e7466396142178876ab8e09939e01cbcb1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503209058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3996e80a92ee9ba8d35a2bf381b69609f3ed6a00a7841e91cfc298c71ba7351d`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 23:50:55 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 23:52:09 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:11 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 11 Dec 2026 23:52:17 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:18 GMT
ENV JAVA_VERSION=28-ea+28
# Fri, 11 Dec 2026 23:52:19 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_windows-x64_bin.zip
# Fri, 11 Dec 2026 23:52:20 GMT
ENV JAVA_SHA256=7d7bac0f72727ded09039184d3947c6300d7f8a3cc2b03341d53cd91e9ca6700
# Fri, 11 Dec 2026 23:52:54 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:55 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:781e36545d6f08e33a84789a6f358b9dfa4f7cef6f2a7b71e85cd631a86d24b6`  
		Last Modified: Thu, 10 Dec 2026 19:19:15 GMT  
		Size: 772.3 MB (772343815 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ed61ab86dbed36bb6db237f7f8a7004d1eb004f1713434e2c905e92b772af803`  
		Last Modified: Fri, 11 Dec 2026 23:53:01 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:86a2f45c595d9800b36c049cc2d3b284446e6696ab6ad8cbd3fe66f5ba745518`  
		Last Modified: Fri, 11 Dec 2026 23:53:01 GMT  
		Size: 352.4 KB (352436 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0263172a9f96dadc3d47e35835dfdf578a55ac6a26a6186a4e9ecb850b1a1079`  
		Last Modified: Fri, 11 Dec 2026 23:53:01 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a396a126a9325a18ac8c8e37639d4fe02f89621c94299b6ee1ea789bb3425200`  
		Last Modified: Fri, 11 Dec 2026 23:53:01 GMT  
		Size: 291.9 KB (291939 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7f9f40e90bd326269c7df7b61dcbbc321ca28f795cdf4cb10f6402b34d432fa2`  
		Last Modified: Fri, 11 Dec 2026 23:52:59 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cbc376f436606735e7be690fb1a5425f121e6f20bd75fc98e2231a3e391d4164`  
		Last Modified: Fri, 11 Dec 2026 23:52:59 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8582d5c83fb47097c06ac10c855770b420e9791511f57fdaaf2900078f09fed6`  
		Last Modified: Fri, 11 Dec 2026 23:52:59 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:57e35c4889535fbc7b5db311e22cb2e5e59df6970c07292de49991eaaa420b00`  
		Last Modified: Fri, 11 Dec 2026 23:53:14 GMT  
		Size: 241.2 MB (241193936 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fba1a677c8e06932b53e723f7a8db80bc059888cf24eca0a861b17ba4bad3b31`  
		Last Modified: Fri, 11 Dec 2026 23:52:59 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
