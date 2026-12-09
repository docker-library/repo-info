## `openjdk:29-ea-1-jdk`

```console
$ docker pull openjdk@sha256:2e5ed6c9c0ffad010cb440317830b2641fdb8bff90eb30bd7f5887ce11432184
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `openjdk:29-ea-1-jdk` - linux; amd64

```console
$ docker pull openjdk@sha256:2f69e1e69edad90b3e6b82c1737b6938fb717b91293319f65f12eec6748a9f8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322117097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f3e22f01caf9b69aa237bbe711658dc8096a122ae8c7c6bc22174e6650d3b66`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 21:42:03 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 08 Dec 2026 21:42:18 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Tue, 08 Dec 2026 21:42:18 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:42:18 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:42:18 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:42:18 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:42:18 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a3000518ba694aa5a5dd10964f2053ac1c4244d9a3808a377d87c905d4170443`  
		Last Modified: Mon, 07 Dec 2026 22:31:54 GMT  
		Size: 37.7 MB (37655861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b758cd100791f41b1289cf7200f224bdf0fe9c9b1778f88f7e51bad06a9d23f0`  
		Last Modified: Tue, 08 Dec 2026 21:42:43 GMT  
		Size: 39.7 MB (39717480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18a9503bef6095c37a863e526c793375d7024921b4b53158d67693d2aab305f7`  
		Last Modified: Tue, 08 Dec 2026 21:42:48 GMT  
		Size: 244.7 MB (244743756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:4542c0ad05fad239d11ed8a53b166f7ae57a8e29eedfa6bf1f3fa412c3b1cea0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09af188ff561de0bb1c5f814325de890a240d4b8cc34a0fb578a84c807e694b8`

```dockerfile
```

-	Layers:
	-	`sha256:4628bec6e2bb348aa68901ee5698c37be6b916962a87a4b4cf744474fe5675fa`  
		Last Modified: Tue, 08 Dec 2026 21:42:40 GMT  
		Size: 2.4 MB (2378672 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:284875d465b8cd2fe7d2bfb4d3deefede27a9f3cf021f3d6708e1368e3113452`  
		Last Modified: Tue, 08 Dec 2026 21:42:40 GMT  
		Size: 18.4 KB (18438 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-1-jdk` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:4e4c854d5a0099d87735149e28ba8cffe1ae5f40c7522bfb9c09d5bcdb797113
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318638126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b698324a4147250a329ca11cdc297b899614c729f64cff94919da703b737a33`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 21:42:04 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 08 Dec 2026 21:42:58 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Tue, 08 Dec 2026 21:42:58 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:42:58 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:42:58 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:42:58 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:42:58 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0fc40bff4febcf3d135912e6e4db95422822b4c708d07626eaf9b00e242afbe9`  
		Last Modified: Mon, 07 Dec 2026 22:31:53 GMT  
		Size: 36.1 MB (36123408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afca0f2dc4c0958302af8f69fc21d6d31cb37f36cd794fe2d6faff79ed7f187e`  
		Last Modified: Tue, 08 Dec 2026 21:43:23 GMT  
		Size: 39.8 MB (39766746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b039fc6ba7221b03071c26eea383a000c031a9b583a532d925179ba8367cdfe`  
		Last Modified: Tue, 08 Dec 2026 21:43:27 GMT  
		Size: 242.7 MB (242747972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:28629f65a504976521f5eb6aafe18ad41e46321cabc7fe3aefef88f323617a82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fda9ac9cc94aac62d21c5161f33f0000a150cacdbf0433c50393e36b8e7b14bd`

```dockerfile
```

-	Layers:
	-	`sha256:d6c9e2e0cd8b50de9a13b1a84f1021bb0f049616e90110e05dcaf4d95996e88f`  
		Last Modified: Tue, 08 Dec 2026 21:43:22 GMT  
		Size: 2.4 MB (2378200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29d200a21033e7a8763d2da27f849f71506ded5d51b9ebaf3d402f6185fe7815`  
		Last Modified: Tue, 08 Dec 2026 21:43:22 GMT  
		Size: 18.7 KB (18653 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-1-jdk` - windows version 10.0.26100.34029; amd64

```console
$ docker pull openjdk@sha256:2502cfaa8cdf7f8c16ee25f0373e29dde5830f2df1eb3016da898a319513edab
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659561651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5610a49e2c94d5cf92f606da809c9c004fa4d27dcc3273cbb54e93d457b75fb`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:21:21 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:21:21 GMT
ENV JAVA_HOME=C:\openjdk-29
# Tue, 08 Dec 2026 22:21:26 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:21:26 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 22:21:27 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_windows-x64_bin.zip
# Tue, 08 Dec 2026 22:21:27 GMT
ENV JAVA_SHA256=b251b41282eefe9f7634a229a96416a186d0aec4049a6ea868ef970eb3df57bc
# Tue, 08 Dec 2026 22:21:52 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:21:52 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fe7081632dbb8e16856c85f28737e43209eab40f323fcd3d4f8204693ef1de11`  
		Last Modified: Tue, 08 Dec 2026 22:12:53 GMT  
		Size: 1.3 KB (1279 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4aec55d7680e09fbecdd9b0e15789d57d4e43466a4d9a774cc1cb4016600d213`  
		Last Modified: Tue, 08 Dec 2026 22:21:59 GMT  
		Size: 360.8 KB (360814 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:73287a6b63d1b6fad8a82d3d940d65a345fb6cb5d3c4b0a5d7b9c6966a5cffa1`  
		Last Modified: Tue, 08 Dec 2026 22:21:59 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ab5e1615898dbc8a1852350a5df3d8b429d3d62fc5c612e2fa5ed6945896b079`  
		Last Modified: Tue, 08 Dec 2026 22:21:59 GMT  
		Size: 343.4 KB (343361 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:74cbbdb7d31d14cc11c317a3da87a6d7a4eaac3b84369033623cd7809185f36b`  
		Last Modified: Tue, 08 Dec 2026 22:21:57 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a90ce60976c5e83ec999b84ef47f394df1ad9ab84fe07e02ba0fbb902d48f2a7`  
		Last Modified: Tue, 08 Dec 2026 22:21:57 GMT  
		Size: 1.3 KB (1305 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:279a639fdcf91866700d068d4e2d188555cb53045519ed58cc76aaad1f9fc53a`  
		Last Modified: Tue, 08 Dec 2026 22:21:57 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f1f29a30df21495130eea464cb94e9713bb399b6d21f1b3b78ce81ea08f333c`  
		Last Modified: Tue, 08 Dec 2026 22:22:13 GMT  
		Size: 241.3 MB (241293301 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7ff50e5fad8c94b1e2c13fe65d03dc4bdaa7585c4e47bb6ea112a9108ef7d193`  
		Last Modified: Tue, 08 Dec 2026 22:21:57 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:29-ea-1-jdk` - windows version 10.0.20348.6016; amd64

```console
$ docker pull openjdk@sha256:12bc7d76e453649aa2a6d9b8e7db6950087eb041a77ccd9b5eab29b6bf49a6ca
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503254709 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08ad22cf0b2b58696ee49ec30c91ec62b8c49e414844232803c5ecc9d8b0749d`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:08:47 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:27:35 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:27:35 GMT
ENV JAVA_HOME=C:\openjdk-29
# Tue, 08 Dec 2026 22:27:41 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:27:41 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 22:27:42 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_windows-x64_bin.zip
# Tue, 08 Dec 2026 22:27:43 GMT
ENV JAVA_SHA256=b251b41282eefe9f7634a229a96416a186d0aec4049a6ea868ef970eb3df57bc
# Tue, 08 Dec 2026 22:28:09 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:28:10 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f858d698ec269e8d8cb6d5f79a1b131c634098d830f642f45aa112e5fdeedaa5`  
		Last Modified: Tue, 08 Dec 2026 22:11:24 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b1b5dea43af42485a9c8792be0819369b1131710d01cf2e979f3629effc9b1dc`  
		Last Modified: Tue, 08 Dec 2026 22:28:17 GMT  
		Size: 351.3 KB (351307 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:43921a47c5898f195f16350ce78788547e437e8165f05f5721dda688eaba9fae`  
		Last Modified: Tue, 08 Dec 2026 22:28:17 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:56662d45e8bfefe704fd3534bd10ced3a8fdb2c8904c4b88757dade61f84196b`  
		Last Modified: Tue, 08 Dec 2026 22:28:17 GMT  
		Size: 325.9 KB (325860 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6bcf4e33a8a478f5150eb7bb19715e8dd87da54c118e32736ec6b5bcc3037a11`  
		Last Modified: Tue, 08 Dec 2026 22:28:15 GMT  
		Size: 1.3 KB (1333 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bf0a90a2595180aafccad70a8f68f4c31de43335bafbd0f6f751a16d519f6189`  
		Last Modified: Tue, 08 Dec 2026 22:28:15 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ce8bc9e9dc5f1284c5b5114c4707c82fccdd08a0e3eb9afb0f1d412287084c58`  
		Last Modified: Tue, 08 Dec 2026 22:28:15 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8f975e06b290b09ec7ec3066b187919bc20c42b13a58d3efcfd52e0476664b88`  
		Last Modified: Tue, 08 Dec 2026 22:28:30 GMT  
		Size: 241.3 MB (241291593 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d8ed6c21454bf97861e5e6bab5946316ed27fa29aadc753667ce461130e298b5`  
		Last Modified: Tue, 08 Dec 2026 22:28:15 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
