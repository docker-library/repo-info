## `openjdk:28-ea-27-jdk`

```console
$ docker pull openjdk@sha256:0e4c93170cbac20cdcef0046d644b2b151a840f9ae0c6e3f215e8d05b9ab9a16
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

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

### `openjdk:28-ea-27-jdk` - windows version 10.0.26100.33828; amd64

```console
$ docker pull openjdk@sha256:bfd1b0b9ac751e7cab1f4241626b1aeef5747161f5d9c37406732480c707c858
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2648993006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fb984c3c315c48c79677b34f72b919c29951c1b0ed87631a276a00339533fe1`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Fri, 04 Dec 2026 22:32:04 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 04 Dec 2026 22:33:36 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 04 Dec 2026 22:33:38 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 04 Dec 2026 22:33:46 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 04 Dec 2026 22:33:47 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 22:33:48 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_windows-x64_bin.zip
# Fri, 04 Dec 2026 22:33:50 GMT
ENV JAVA_SHA256=2005a92b1366dcccd9eca11a37a00b620aca60f64e52bb3a97421ed145829109
# Fri, 04 Dec 2026 22:34:22 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 22:34:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9defc15cca887258ad49b1f75aa00c54b7a6a070717bc0cd09bcae97046b4b3c`  
		Last Modified: Fri, 13 Nov 2026 18:53:03 GMT  
		Size: 884.0 MB (884008369 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dbb1166a2c499de0dc94c9749ac05ef7c9903e8f19cc92f9ef60711185a44139`  
		Last Modified: Fri, 04 Dec 2026 22:34:29 GMT  
		Size: 1.3 KB (1306 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:51996c10b352b4ecff10f0ed6456f3f2012c7dfba9444bfd513bc4ae1c72b316`  
		Last Modified: Fri, 04 Dec 2026 22:34:30 GMT  
		Size: 380.5 KB (380521 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c18d83e0d89e300f066c9224f4869f9469dad7f1989e1b4d93070da09b5b4d84`  
		Last Modified: Fri, 04 Dec 2026 22:34:29 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:972e645ec5507dba85e13b99e51ec50f20d2c44e5eb78c6cc9c23c3cc1b65c97`  
		Last Modified: Fri, 04 Dec 2026 22:34:29 GMT  
		Size: 321.8 KB (321778 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2853bc2e191691f7989621782197ceb555bf838b5dea8bc8bf9efa321bf57d6b`  
		Last Modified: Fri, 04 Dec 2026 22:34:27 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2c593ee377a10ea7765aadab92068ede87eafab12ba604df3e504664e0894664`  
		Last Modified: Fri, 04 Dec 2026 22:34:27 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:81b2caf0997730a0f99e497db3ab1d99366b9e74ef6493473cc1bd2fda4ed8d1`  
		Last Modified: Fri, 04 Dec 2026 22:34:27 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:95c18dbdd553a5604a2168ca6f13ee73aad068c385f745224dcafd9ae9486b10`  
		Last Modified: Fri, 04 Dec 2026 22:34:42 GMT  
		Size: 241.2 MB (241215321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:96dc63d43663f760113f44d1004f32bb379e574a3cd698da9d4c5a850ec73b8a`  
		Last Modified: Fri, 04 Dec 2026 22:34:27 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-27-jdk` - windows version 10.0.20348.5873; amd64

```console
$ docker pull openjdk@sha256:11941a7caea7e2ccd1c396d8104799c28ca3a2fe5d9a44e89fc7dd6f4df9d73f
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2487969239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:635afabcb9e2986564fb6c9966fab872fbaaedd2537389115d766a83111dabca`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Fri, 04 Dec 2026 22:55:31 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 04 Dec 2026 22:56:50 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 04 Dec 2026 22:56:50 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 04 Dec 2026 22:57:01 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 04 Dec 2026 22:57:02 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 22:57:03 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_windows-x64_bin.zip
# Fri, 04 Dec 2026 22:57:04 GMT
ENV JAVA_SHA256=2005a92b1366dcccd9eca11a37a00b620aca60f64e52bb3a97421ed145829109
# Fri, 04 Dec 2026 22:59:15 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 22:59:16 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:514cbd3dfae445158cf4fa5649b0749cf2aab51510ffee9cbb4a56b3d3adc7d4`  
		Last Modified: Fri, 13 Nov 2026 18:51:30 GMT  
		Size: 757.1 MB (757071602 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:066776f544d36c057f524fd1c3b628f5e306ebf34acebb721ae8b68a801b42f9`  
		Last Modified: Fri, 04 Dec 2026 22:59:22 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2f45be1a00af26e45e01a2f682920dd7e158d77416a24f1e65a245c457513377`  
		Last Modified: Fri, 04 Dec 2026 22:59:22 GMT  
		Size: 362.3 KB (362288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e68be23ffea7f174c227b636462f3e474177392368477f850329a216b9ef5afb`  
		Last Modified: Fri, 04 Dec 2026 22:59:22 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:23b8bf006a3c51bd5b54f353b9ea0ccdd2d2a69a64c15c9ce0a03923b4d0e7b6`  
		Last Modified: Fri, 04 Dec 2026 22:59:22 GMT  
		Size: 298.8 KB (298803 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:491b914da66fd790714f817624527e7f1a17e78f2947b68b5e0b8cbfca14b607`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2505b61ea980ee8b1fce1d7c88df519c59148c84b07d146886cc56339f7914ce`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:456e031e9b7d5ac879f308d8f3d417693aa0e68e4be2e93039bbf51be8f3c042`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fd82e5e78d8bae3f894275b635b8ca9e6cab5b02eec44b372677f35927096191`  
		Last Modified: Fri, 04 Dec 2026 22:59:36 GMT  
		Size: 241.2 MB (241209648 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a7c05bfa2d101c897f423eb402e3f6132c29ee76a3a4aa6b46333d2cce8ecad2`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 1.3 KB (1303 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
