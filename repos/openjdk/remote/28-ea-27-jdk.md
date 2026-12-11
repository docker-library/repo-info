## `openjdk:28-ea-27-jdk`

```console
$ docker pull openjdk@sha256:6ea11e7aaf6f6bb3ad7330bd4f954ecd59bcf40a08591ad5cdb3ce85665858fe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-27-jdk` - linux; amd64

```console
$ docker pull openjdk@sha256:d98ecf1c6bb54b9abe29095d9786c21a3fdbf230453f34835356b4664d26a54b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.0 MB (322030755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc76c062c92000e6d289eed81e2aa6493d72ca3a7d78e4aaf5d5b9c0867f8131`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:10:36 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 07 Dec 2026 23:10:50 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 23:10:50 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 23:10:50 GMT
ENV JAVA_VERSION=28-ea+27
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a3000518ba694aa5a5dd10964f2053ac1c4244d9a3808a377d87c905d4170443`  
		Last Modified: Mon, 07 Dec 2026 22:31:54 GMT  
		Size: 37.7 MB (37655861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46f0c19ac0d7ea33070e0918fec4c5d81a9d29a241bdc8b6b4ce0ff3554454a4`  
		Last Modified: Mon, 07 Dec 2026 23:11:16 GMT  
		Size: 39.7 MB (39717399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a0c1cb2f42c8b467a98e57afbf15a6f089114ced01bde052740058b3435dcb1`  
		Last Modified: Mon, 07 Dec 2026 23:11:21 GMT  
		Size: 244.7 MB (244657495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:4422ccc9c369ebdcf35eb2a276487c6e26b7de425ff8133b7f6056eb31749703
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397155 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0515aa1518056cf2fd3b6cceb6004eb8f565155b80f73d6b88b8b628a0b48770`

```dockerfile
```

-	Layers:
	-	`sha256:2d89a001fac95cefa3248586a1819f180d4207ec2398759c7b1d16f2b550d819`  
		Last Modified: Mon, 07 Dec 2026 23:11:15 GMT  
		Size: 2.4 MB (2378692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd94b5201325afca642c8ff352dbaa7743a3a571b87def94abf6644f4402766a`  
		Last Modified: Mon, 07 Dec 2026 23:11:14 GMT  
		Size: 18.5 KB (18463 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-27-jdk` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:b7479fd4d3782e10873bb88627c77181cd532e11c73e984a8e59f0fac8816d06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318562747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcd6c455e2e7de89625e861b09aeede806cf8485223406c320655632cf647815`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:55 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:10 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 07 Dec 2026 23:10:10 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 23:10:10 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 23:10:10 GMT
ENV JAVA_VERSION=28-ea+27
# Mon, 07 Dec 2026 23:10:10 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 07 Dec 2026 23:10:10 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0fc40bff4febcf3d135912e6e4db95422822b4c708d07626eaf9b00e242afbe9`  
		Last Modified: Mon, 07 Dec 2026 22:31:53 GMT  
		Size: 36.1 MB (36123408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9b48d47b267f197ec1014776ce6cff63b7cb844f1aa60da813639084b08724f`  
		Last Modified: Mon, 07 Dec 2026 23:10:37 GMT  
		Size: 39.8 MB (39766896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e625c7d4124c0f23a12728ed8ef13b0ab4220dfe125d77a704972355d5b172c`  
		Last Modified: Mon, 07 Dec 2026 23:10:40 GMT  
		Size: 242.7 MB (242672443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:c6e556a52c049ed7922c6abc45a513aad39b6767d9b04a36c09f5a3028958055
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396899 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd6e52c8578a5124dea9340bb1eb7baa0b4ab13e69225efb7415c8f5f380b45a`

```dockerfile
```

-	Layers:
	-	`sha256:0352a67266e7a58d361819936398af5cdd8ed049d552ea68cd4e3f586ff67642`  
		Last Modified: Mon, 07 Dec 2026 23:10:35 GMT  
		Size: 2.4 MB (2378220 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d47b4e9776bd01f917385929bf245a374f43467f2f1c6f2243fbf063d3b67cea`  
		Last Modified: Mon, 07 Dec 2026 23:10:35 GMT  
		Size: 18.7 KB (18679 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-27-jdk` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:b4cdb5eb65a6a941cb243b88f31ba4fed4f61894dca288df26377553b6f473c8
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659803909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a472fb1dcb272f007feb6bb664aec3662368443a90d8076fb40b055ab53cf5e7`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:40 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:45:27 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:45:28 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 11 Dec 2026 00:45:33 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:45:34 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 11 Dec 2026 00:45:35 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_windows-x64_bin.zip
# Fri, 11 Dec 2026 00:45:35 GMT
ENV JAVA_SHA256=2005a92b1366dcccd9eca11a37a00b620aca60f64e52bb3a97421ed145829109
# Fri, 11 Dec 2026 00:46:04 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:46:04 GMT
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
	-	`sha256:9fd060538f87f2f296af8725e9f64d9d356f5cab0ed42fffab29612a54e053b5`  
		Last Modified: Fri, 11 Dec 2026 00:36:50 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9eeefc9876efd45f5fb9114e606787a6505e24c93c489dfecd4e1a01a9fc2daa`  
		Last Modified: Fri, 11 Dec 2026 00:46:11 GMT  
		Size: 357.9 KB (357905 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6e671d604d76db03fe0417f35db72abea21a9fa893134aff7c5780879de0e0cd`  
		Last Modified: Fri, 11 Dec 2026 00:46:11 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e4437f0a48a260d3819ee2eaf4a5c28acba64d4e06371b56f39666a18ff967bb`  
		Last Modified: Fri, 11 Dec 2026 00:46:11 GMT  
		Size: 341.6 KB (341594 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bb5670dfd48f5e52015db945a50331aca8e48df2a95a0c9e2a33cf14aa06aa85`  
		Last Modified: Fri, 11 Dec 2026 00:46:09 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f631b2911365c77db68dad10dc5dd0545c40f28ab3e7609b17a7a1562428febb`  
		Last Modified: Fri, 11 Dec 2026 00:46:09 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d5c112735ea76e83396767b8c680b98214e44c61a8390a749092e1d004c4b031`  
		Last Modified: Fri, 11 Dec 2026 00:46:09 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:19b25d5afd0036369df1364fd651c338c5e651ae2fe5f2daa97e3f7249f0c6b9`  
		Last Modified: Fri, 11 Dec 2026 00:46:24 GMT  
		Size: 241.2 MB (241227486 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:37b523705adaafd47e5672ed4cdee33f2dd8a429c224cacf58e1f6d964a5f5b2`  
		Last Modified: Fri, 11 Dec 2026 00:46:09 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-27-jdk` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:9de05a1482c4f66c1cafb6bc4f904348767b4d7cf177dc888a396f26399fa01d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503270795 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e75c6a58db7e2e141ce4c56171fb11827bb41828c042adc01c902a059999c56`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:31 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 01:01:57 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:01:58 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 11 Dec 2026 01:02:04 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:02:04 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 11 Dec 2026 01:02:05 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_windows-x64_bin.zip
# Fri, 11 Dec 2026 01:02:05 GMT
ENV JAVA_SHA256=2005a92b1366dcccd9eca11a37a00b620aca60f64e52bb3a97421ed145829109
# Fri, 11 Dec 2026 01:02:37 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:02:38 GMT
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
	-	`sha256:979135006c52241c1fe4a37eacfe4e6831cb6c23c6c7051fd51e27aea2fa8801`  
		Last Modified: Fri, 11 Dec 2026 00:39:04 GMT  
		Size: 1.3 KB (1271 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ec911fb5e681273161bb47065ae4dee9e781923ec1ba45c76b24fda8e99649c5`  
		Last Modified: Fri, 11 Dec 2026 01:02:45 GMT  
		Size: 351.1 KB (351132 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:990d2617ce89c0478d5749a2c20ffd6374e4696dbd5df7546eddd1f0b52986c8`  
		Last Modified: Fri, 11 Dec 2026 01:02:45 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5b5f5dfc40cc26b1e334dd42ee86444c4430ba131559d5d2ff04a373fb629c7`  
		Last Modified: Fri, 11 Dec 2026 01:02:45 GMT  
		Size: 325.7 KB (325675 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f2a39f7f10ec973f0aca01e9501b7962152f974201bb9070e8ce87d588a1e92a`  
		Last Modified: Fri, 11 Dec 2026 01:02:43 GMT  
		Size: 1.3 KB (1302 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:43bb219e59ebd712b4e6894b1f858bd16a98e1e9fb6e4647bd76c1ae5beafe85`  
		Last Modified: Fri, 11 Dec 2026 01:02:43 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7a4a0167fd10400053edfc31786c955d9be1e1dd69476b6332422e4afaa531cc`  
		Last Modified: Fri, 11 Dec 2026 01:02:43 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7284076add6c3de4d86167278f44fb8fd08a4d0cc2614a4cb0e92afa36ac2d30`  
		Last Modified: Fri, 11 Dec 2026 01:02:58 GMT  
		Size: 241.2 MB (241223294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4b934ddd759876f2bb91d08370374cfdce17727989197448f12e82bda4c9571c`  
		Last Modified: Fri, 11 Dec 2026 01:02:43 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
