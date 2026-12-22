## `openjdk:29-ea-3-jdk`

```console
$ docker pull openjdk@sha256:5e0e680750dc662a05c7c7a25e375b1030d3cdf14df54dec4f60c08d9173324d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:29-ea-3-jdk` - linux; amd64

```console
$ docker pull openjdk@sha256:268095b59250b016f1aabaf626dac88e9da56d0163d68d21f36d27c85d249b40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.2 MB (322169829 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e926facc3add041a5047b9f80d4e7f54eeeec625d3ba0b2694c5ab1903be0ddc`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:23 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:15:43 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:15:56 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Tue, 22 Dec 2026 02:15:56 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 02:15:56 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 02:15:56 GMT
ENV JAVA_VERSION=29-ea+3
# Tue, 22 Dec 2026 02:15:56 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 22 Dec 2026 02:15:56 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:372db0471bf554637392ee972efdc5d9087eb8b08b8ef768f8db20199496fde3`  
		Last Modified: Tue, 22 Dec 2026 01:06:37 GMT  
		Size: 37.7 MB (37669054 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a4ccd72e68e227568cb7aff3a201deb25955f4262418ca3308ff418df8bca5`  
		Last Modified: Tue, 22 Dec 2026 02:17:00 GMT  
		Size: 39.7 MB (39729048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0092646912db1bc2a05dee1230222dbe5dfb77e99ff0325061f1c4aeac1374b`  
		Last Modified: Tue, 22 Dec 2026 02:17:04 GMT  
		Size: 244.8 MB (244771727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:0f94f329f2a959206b6ae78483e2eb8216f33d29a68bff0fde780a34ebaa0316
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:290938292c45a3ee38ae5123c601442be84a58dc3c0f93648181a017edeb50cd`

```dockerfile
```

-	Layers:
	-	`sha256:8f3d435421cb62406a53c88fe3ff1fbd79c566c3ebaf4f3b9597a10842d528fe`  
		Last Modified: Tue, 22 Dec 2026 02:16:58 GMT  
		Size: 2.4 MB (2414071 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de7b04cf87d626e5148ce187e3ab87ec2fd58ee83a26c5398b9b64b6c2a0bd5a`  
		Last Modified: Tue, 22 Dec 2026 02:16:58 GMT  
		Size: 18.4 KB (18439 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:de038c9f9293a0b45028b52b0aca8efc127155cc4e40d283189462ed6598312a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.7 MB (318674818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfd192ff40f71cb54b70b65978c79f6f76a080e10fc6010491344df4f6d4406b`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:14 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:14 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:16:14 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:16:30 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Tue, 22 Dec 2026 02:16:30 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 02:16:30 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 02:16:30 GMT
ENV JAVA_VERSION=29-ea+3
# Tue, 22 Dec 2026 02:16:30 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 22 Dec 2026 02:16:30 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a8b2dbe724ff5275dce4a6c649a0d31243c6a1f41949e7c5315a944b9e81eecd`  
		Last Modified: Tue, 22 Dec 2026 01:07:28 GMT  
		Size: 36.1 MB (36131773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4973ff881b35c3c93f591ccfcbcac4e91ca4f968ccd7ddd8b4b87961e5b2003a`  
		Last Modified: Tue, 22 Dec 2026 02:17:31 GMT  
		Size: 39.8 MB (39788365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2244ec1c668aabf8e00af87ef0fe2e883b8df9723c07469c063128617eb708e8`  
		Last Modified: Tue, 22 Dec 2026 02:17:35 GMT  
		Size: 242.8 MB (242754680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:91b82d67b5b7ec69e1e0e08bda8caa33ce940fd274b63a5a7346f129fd661e4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d55879eeaba963ed6980a26ed942bca1b2391b5a304adfdf686fe2d2a411d51a`

```dockerfile
```

-	Layers:
	-	`sha256:bd24354a5ee28ff51bd7bb8727d4d29059b4235de10abebae07a42163ed68aa4`  
		Last Modified: Tue, 22 Dec 2026 02:17:30 GMT  
		Size: 2.4 MB (2413599 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9b73c63ca8139ba5ff0fbc461ecdec585b0da78a0002f98f93239f4520fad35`  
		Last Modified: Tue, 22 Dec 2026 02:17:29 GMT  
		Size: 18.7 KB (18654 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:ff671a3f176e9e7c5e4182319e6b92b75850bba8203e7674aefc6fbb50429403
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659985630 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebec791fc4c8fca9c97518c8aff7e013f6a74db3c1d73ccb36f4b26b90628648`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 18 Dec 2026 22:35:46 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 18 Dec 2026 22:36:51 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:36:52 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 18 Dec 2026 22:37:00 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:37:00 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:37:02 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_windows-x64_bin.zip
# Fri, 18 Dec 2026 22:37:03 GMT
ENV JAVA_SHA256=04287a3dcb7ff722bbbb81d049fb8284a454db9f7ffb33313cb49673762749d5
# Fri, 18 Dec 2026 22:38:22 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:38:24 GMT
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
	-	`sha256:897ea482dc8f90903717e6a7eba9655efb866740d5848f684273f8680fc5549a`  
		Last Modified: Fri, 18 Dec 2026 22:38:30 GMT  
		Size: 1.4 KB (1353 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:69350b11164dc81e12b65f207c59f4820e4e9f8670519b6c189fe2527574684e`  
		Last Modified: Fri, 18 Dec 2026 22:38:30 GMT  
		Size: 380.0 KB (380012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bae32b1b423d5783b72ffa80ee2ed7277d0143cb2dabc3cfbdee73a5e2e96d2b`  
		Last Modified: Fri, 18 Dec 2026 22:38:30 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:221328377a905edc9658876178b6f1402214f74cc3b322a29c6c479a8a4d0f4e`  
		Last Modified: Fri, 18 Dec 2026 22:38:30 GMT  
		Size: 367.1 KB (367149 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:053f112b0197f68a13364e0606cb6dfcd5be7751057b6738000fe8a53a17aca7`  
		Last Modified: Fri, 18 Dec 2026 22:38:28 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:685aa0b4a2fdb83714eeed5c4029537c691797919d22b861cf5956abff2f356b`  
		Last Modified: Fri, 18 Dec 2026 22:38:28 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f04c5bc04fb8eb170ee675c0aa6b85900c26a17f6c8410450e94335c78fd6500`  
		Last Modified: Fri, 18 Dec 2026 22:38:28 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:42d5ccc5b78c0a4ceb5943560ff7619a24cf6378bd730420ee812840c6dfe70d`  
		Last Modified: Fri, 18 Dec 2026 22:38:43 GMT  
		Size: 241.4 MB (241361557 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:faa051d3a9c214b4787fbbbdeb823e72cb15716136073cceae6392e23e822c7c`  
		Last Modified: Fri, 18 Dec 2026 22:38:28 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:29-ea-3-jdk` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:7eb6122e48083f355054c30400546dc1c2f565bbef715621b15a270c6c6e4f0d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503408830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f50ee500c220f8c2f3344ef71ee449c9afe6fc1dfcad6065983885a380fe993b`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 18 Dec 2026 22:38:08 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 18 Dec 2026 22:39:20 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:39:21 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 18 Dec 2026 22:39:30 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:39:31 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:39:32 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_windows-x64_bin.zip
# Fri, 18 Dec 2026 22:39:34 GMT
ENV JAVA_SHA256=04287a3dcb7ff722bbbb81d049fb8284a454db9f7ffb33313cb49673762749d5
# Fri, 18 Dec 2026 22:41:26 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:41:28 GMT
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
	-	`sha256:cb5cf332688c925145aafb4fd2513bb7819c4e357d3170475cfb0cc032e8c22a`  
		Last Modified: Fri, 18 Dec 2026 22:41:34 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3a72c2ae5f8dd402b8c1f8ef0e9bc6071178c8d14bd8edc97757dcfa3ef92c88`  
		Last Modified: Fri, 18 Dec 2026 22:41:34 GMT  
		Size: 365.1 KB (365095 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9ee11d4e084b7e51482193920d01a6a70612227a9d2a7adc1801d4d30c75d191`  
		Last Modified: Fri, 18 Dec 2026 22:41:34 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:79fea8ee740269cc59a61c01870a0208a4437f91e1d0a5345b21cb579967100e`  
		Last Modified: Fri, 18 Dec 2026 22:41:34 GMT  
		Size: 339.4 KB (339418 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cc2aa2f55d8ce85a174b7aed0960c36ecabc1c97996bb34f990cc444c3992b6c`  
		Last Modified: Fri, 18 Dec 2026 22:41:33 GMT  
		Size: 1.3 KB (1329 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:acaf6105d04fd642f17a9f9f3b93bfd63b6ea5e45c8f996d8117b70a1f07ecb9`  
		Last Modified: Fri, 18 Dec 2026 22:41:33 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:210cab5cc903a2c9924995f68a67ef9b3dd1837945e7185d71a55e8a8e7ba8d4`  
		Last Modified: Fri, 18 Dec 2026 22:41:32 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a5aeac24ec2830c610742eb10e08f18411532a7a580332fda92828f5f3543451`  
		Last Modified: Fri, 18 Dec 2026 22:41:49 GMT  
		Size: 241.3 MB (241333530 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a7262cd012ae68f6cff18e5d6d0f5322b91d259c2233e263f079b2b7e1381408`  
		Last Modified: Fri, 18 Dec 2026 22:41:33 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
