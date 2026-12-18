## `openjdk:28-ea-29-jdk`

```console
$ docker pull openjdk@sha256:979d5df53bb8710cf2cbe3a664065d1916552e5682d0e5ca152ac1d915229ace
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-29-jdk` - linux; amd64

```console
$ docker pull openjdk@sha256:ec8aad17e90fda4421a40ce9af0a8dee35e389ebdaf943be8f55ebd991b18f87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322084705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa54f71fd6bb388b551091adcc9f28d9d834fa0579cf0d3115944771fdf0f18c`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:30 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:30 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 22:30:09 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 22:30:20 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Fri, 18 Dec 2026 22:30:20 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:30:20 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:30:20 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:30:20 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:30:20 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0bd7b6466723e6a788be5c59fbd0a8c6559c0ce577b80ade61c8d245e3b2553f`  
		Last Modified: Mon, 14 Dec 2026 21:42:41 GMT  
		Size: 37.7 MB (37670539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00a3a93f92b7b971cae1c862d1a7751ac9a877287a5b1764e70747f8f58ccd68`  
		Last Modified: Fri, 18 Dec 2026 22:31:10 GMT  
		Size: 39.7 MB (39730098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d138ffbb633a342c9a3bb71f5dd9eab704f4b3c606f6a823f9501773fcf5eee0`  
		Last Modified: Fri, 18 Dec 2026 22:31:14 GMT  
		Size: 244.7 MB (244684068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:0c873de0151c69282dfb40776b64e7f3bc99847d47b46bd884f204dec7731917
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:889200ea3961d2c8926ed6af5ccba962ee855fbd59910bab2b999e479d8e6bb1`

```dockerfile
```

-	Layers:
	-	`sha256:f34e71931c8df2a201d455e8f11ceaa18f846453f3350e79fbc7f6015bb8e113`  
		Last Modified: Fri, 18 Dec 2026 22:31:09 GMT  
		Size: 2.4 MB (2414079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d1daeffdbc5ff72695d33f45dfca6a47679e0a219a7a88e0a57629189dac9454`  
		Last Modified: Fri, 18 Dec 2026 22:31:09 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:ce0816782cec794b81feb6a618f33bfb3c10ed10821bc0e9fbf8e5aa9b84162e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318622711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59bad8e7e813f50cc6ecd8fab4bd821341ee4505423d1840c9eef286509bc25a`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:37:46 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:37:46 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 22:30:11 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 22:30:23 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Fri, 18 Dec 2026 22:30:23 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:30:23 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:30:23 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:30:23 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:30:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9bc4e977147c937f2dade90238abaa95c7eb9dc4003f7c5bdace1243d9fe6d1c`  
		Last Modified: Mon, 14 Dec 2026 21:37:56 GMT  
		Size: 36.1 MB (36132588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb7def32935fb808c0ba1cc057cddf3358dd746398a7109bded6b77a362fd93`  
		Last Modified: Fri, 18 Dec 2026 22:31:20 GMT  
		Size: 39.8 MB (39794121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7f6f13e7ca006aaf66e1c7e09c0d80e6cefc7761ab55f092df6812df9fcb727`  
		Last Modified: Fri, 18 Dec 2026 22:31:24 GMT  
		Size: 242.7 MB (242696002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:701754cde5a79f67944d31e0042306a957117b28dda86e2504d8c78bdcb5cb3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0695d84b80ce0d4ed3031a9e791b96ccdadb53450bf5ed48c42208568489bd6`

```dockerfile
```

-	Layers:
	-	`sha256:3284ae2225ea474ea4715818089cf6629d6800ba70173b88097bd8e4711b6f1b`  
		Last Modified: Fri, 18 Dec 2026 22:31:19 GMT  
		Size: 2.4 MB (2413607 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95a5fcb7158a818f86191b8d4489ccf8a0927cf8bfd945715683a8878121a49b`  
		Last Modified: Fri, 18 Dec 2026 22:31:19 GMT  
		Size: 18.7 KB (18678 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:924b5a548ebac627ebda9e74b2e001ae55cbdb719a23da54a1fb0dce0bdafcfe
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659928033 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b09fa413b566b975f7a085d9abe2edf4129f9e48c1f0d600779ddf3ded5081`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 18 Dec 2026 22:34:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 18 Dec 2026 22:35:25 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:35:25 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 18 Dec 2026 22:35:34 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:35:36 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:35:37 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_windows-x64_bin.zip
# Fri, 18 Dec 2026 22:35:38 GMT
ENV JAVA_SHA256=afac71b122dbe4b2ae9f98643c5521af334e4652902bdb2a8b026e48a2f2ac07
# Fri, 18 Dec 2026 22:37:06 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:37:07 GMT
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
	-	`sha256:20aa535f81c30d467b3a3beb1f501d0b4b735532c1f5297ccc26dc529cb1ec68`  
		Last Modified: Fri, 18 Dec 2026 22:37:13 GMT  
		Size: 1.3 KB (1303 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6747c423398d93434969fd1094a74b1cc7d8ea68e590a3bec3da62ba61bec624`  
		Last Modified: Fri, 18 Dec 2026 22:37:14 GMT  
		Size: 380.3 KB (380331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:36e4da5b26ead7f7111c65befc57deeb4bcea4db3d5de261650dedb0b7add84b`  
		Last Modified: Fri, 18 Dec 2026 22:37:13 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66e70af1c988f07d69f67050be33034df2951982170ed466a64dff73b0cd98cb`  
		Last Modified: Fri, 18 Dec 2026 22:37:13 GMT  
		Size: 367.1 KB (367113 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9f51a0e782713bc2f1158f62cc337118e04dc940a258b557b26eafcf6ab36b85`  
		Last Modified: Fri, 18 Dec 2026 22:37:12 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c67860041cfd832396328d57b8d97c601b11299b0688b25096c6222b869de6fd`  
		Last Modified: Fri, 18 Dec 2026 22:37:12 GMT  
		Size: 1.3 KB (1309 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:119a0062cc88b8a1ac7471365a875d11780948e07eb1c23506c3fd2f6eb52d27`  
		Last Modified: Fri, 18 Dec 2026 22:37:12 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:299ace1de58032bec0d3536ee0d966060d38fd65ebb4731e10b8db7da8e6b536`  
		Last Modified: Fri, 18 Dec 2026 22:37:28 GMT  
		Size: 241.3 MB (241303679 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df0d8cec4f4295c78e699188ebef93ca17801f027c5308236c298890e11ec7c6`  
		Last Modified: Fri, 18 Dec 2026 22:37:12 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-29-jdk` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:bab209a11704da90f0c6b211e91e5e88ac22ef2dfb9a0f1116ab92a58e641688
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503289009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21db7ddcdd1d1f32e9b4298c92cc1899d8556ffaf163f8f6275a179c7d684deb`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 18 Dec 2026 22:34:46 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 18 Dec 2026 22:36:01 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:36:02 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 18 Dec 2026 22:36:11 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:36:12 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:36:13 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_windows-x64_bin.zip
# Fri, 18 Dec 2026 22:36:14 GMT
ENV JAVA_SHA256=afac71b122dbe4b2ae9f98643c5521af334e4652902bdb2a8b026e48a2f2ac07
# Fri, 18 Dec 2026 22:38:05 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:38:07 GMT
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
	-	`sha256:fa0d5ba6d790914d40d49a28e910023d938cccc6520ea439fb590f2479c05b19`  
		Last Modified: Fri, 18 Dec 2026 22:38:16 GMT  
		Size: 1.3 KB (1340 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:03fd4207b595005b314767f298e7303b7ecb9509c6c9f666c465074ac36598c5`  
		Last Modified: Fri, 18 Dec 2026 22:38:16 GMT  
		Size: 365.1 KB (365128 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a61a4ba98eb15b62fc4d22cb9160c879605d95871fdc3e16d5f85d0d967fb86b`  
		Last Modified: Fri, 18 Dec 2026 22:38:16 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b76ccac6a43ee8edb5a3ebe886124c230766ac01660ee1e4f6bb24969c36643b`  
		Last Modified: Fri, 18 Dec 2026 22:38:16 GMT  
		Size: 305.5 KB (305511 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a6b88715c8cf2506ac6dedcd89d08d071fa846f2fab5ed3a50c756ec93b5ab0e`  
		Last Modified: Fri, 18 Dec 2026 22:38:14 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bc00decf2c9c72a2d447858d9e535d82d4861f0b2d1cb4f6d1ad6cfb3cbfab3f`  
		Last Modified: Fri, 18 Dec 2026 22:38:14 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:91adf10caa9605b4719924cb20ff4587c9276912335cdd5f239015b536fe4b8f`  
		Last Modified: Fri, 18 Dec 2026 22:38:14 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ebdc323e92892dace79c9b1de1350f2cd07c3381f8a25cca18156742157696fb`  
		Last Modified: Fri, 18 Dec 2026 22:38:30 GMT  
		Size: 241.2 MB (241247642 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:987d3875f9bc5cca097b82f337329773083c97656c1d07c34d4816273b960f13`  
		Last Modified: Fri, 18 Dec 2026 22:38:14 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
