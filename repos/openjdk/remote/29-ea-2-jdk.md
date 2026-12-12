## `openjdk:29-ea-2-jdk`

```console
$ docker pull openjdk@sha256:8b0b4b5d01bb67324054d8e77280533e85ae7046d159eb2ad64f4b9bd1e4ee8c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:29-ea-2-jdk` - linux; amd64

```console
$ docker pull openjdk@sha256:460a67826613da6f863d38c81b07314fc8178118c1f9fcc0be65506949c3de5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322067053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a7b5589c32aaec39981faae972bc2160d97e1bcb4f46f306b2432ec99d7d5cb`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:01:15 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:03:22 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Sat, 12 Dec 2026 00:03:22 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:03:22 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:03:22 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:03:22 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:03:22 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a3000518ba694aa5a5dd10964f2053ac1c4244d9a3808a377d87c905d4170443`  
		Last Modified: Mon, 07 Dec 2026 22:31:54 GMT  
		Size: 37.7 MB (37655861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06811155e7f97220591c5360243d1018139fdae7cfcaaa031bf9e0472b4b0598`  
		Last Modified: Sat, 12 Dec 2026 00:01:53 GMT  
		Size: 39.7 MB (39717415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5ab1bfe3f1a65394b1b80655ff21a7093a03fe5fa8cb6ffd3d98be44a43f2`  
		Last Modified: Sat, 12 Dec 2026 00:03:50 GMT  
		Size: 244.7 MB (244693777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:3cfa004fed2742a592c3b7a49394987a51d6c782a57ad1cc895c32015330cfd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad968db0fb647dbd2bc688eed22dbd84bf00d6e90a11e19221a292f5e4ffb20c`

```dockerfile
```

-	Layers:
	-	`sha256:5c2262d90f50b70299d3d0785c4cb6a9530a96f65747c9bb1fe4d820276254c5`  
		Last Modified: Sat, 12 Dec 2026 00:03:45 GMT  
		Size: 2.4 MB (2378674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09882c1a5d8e3604206ed2cf7b89633d22ae51a54fa9c50d75109b0e2dc6a443`  
		Last Modified: Sat, 12 Dec 2026 00:03:45 GMT  
		Size: 18.4 KB (18438 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:c48b4af906f813b76e4d904e6e1cef50e1cdbe5ba5ff935882ba5e984093573e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318605670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e91ed067993cdc791d6fc9f4b147cf553010ee741ac2333c98cce8fb94633103`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:03:40 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:03:55 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Sat, 12 Dec 2026 00:03:55 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:03:55 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:03:55 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:03:55 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:03:55 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0fc40bff4febcf3d135912e6e4db95422822b4c708d07626eaf9b00e242afbe9`  
		Last Modified: Mon, 07 Dec 2026 22:31:53 GMT  
		Size: 36.1 MB (36123408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e193c846905d0ed7c1b9422bf6d0455063c197f3de89b1fd38417b70a29ebc0`  
		Last Modified: Sat, 12 Dec 2026 00:04:21 GMT  
		Size: 39.8 MB (39766681 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b9c48fc1e4a2e2160a24a530516b6a0859f21412bb9394b2f5f47a37160bc28`  
		Last Modified: Sat, 12 Dec 2026 00:04:25 GMT  
		Size: 242.7 MB (242715581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:67cf88512b93265c38b8d5ca8257470dd171d31addc6ef3c70ce596a61bc0129
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34bdd1db69fa95a8040eadeb41bac1eeae8b7551a1ec90c49615f182bf9bd257`

```dockerfile
```

-	Layers:
	-	`sha256:aa0af1dcb9f877698d2b6792a1884139aaad952388d22618dd37b5be48ea642d`  
		Last Modified: Sat, 12 Dec 2026 00:04:19 GMT  
		Size: 2.4 MB (2378202 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7296a7bd5a120b6bb6bd09560263f2780414284b6cf98a0999e12ccafa116ea8`  
		Last Modified: Sat, 12 Dec 2026 00:04:19 GMT  
		Size: 18.7 KB (18653 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:f2bef61c7ae346064d41e4db92526c73f6fcca0cc59adfa15bd940555afe798d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659853962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d92034728259734b244ff2250f471d737245f0695a5021b4358ea653d67274a`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 23:53:54 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 23:55:16 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:55:17 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 11 Dec 2026 23:55:27 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:55:29 GMT
ENV JAVA_VERSION=29-ea+2
# Fri, 11 Dec 2026 23:55:30 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_windows-x64_bin.zip
# Fri, 11 Dec 2026 23:55:32 GMT
ENV JAVA_SHA256=7c0611f4248c348fae683ccd9fc0caa1a472c80f749e535da3a6572290941fca
# Fri, 11 Dec 2026 23:56:05 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:56:06 GMT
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
	-	`sha256:e1cac93409ede01a3be154732e980b58a970dde414ae6d8768e33ac3764b0a4c`  
		Last Modified: Fri, 11 Dec 2026 23:56:12 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:87fdb9d9a3c6534917796e631e40aa154c61aa7ec61f25f78a123542274efba8`  
		Last Modified: Fri, 11 Dec 2026 23:56:12 GMT  
		Size: 360.4 KB (360375 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c956f42924e2f7c54fb1cd3709f0b82857d42ece3313997faedf6af13b3b61e2`  
		Last Modified: Fri, 11 Dec 2026 23:56:12 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:32f6f6c98e0e7d70cd6c3112b18f94dd952cc4d32684c91e8096a87a8d25ab87`  
		Last Modified: Fri, 11 Dec 2026 23:56:12 GMT  
		Size: 342.6 KB (342592 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d134d6cb6f5b20c5e78e315ceb3f9ac6fdbe445768f7af0090bc389dca67a117`  
		Last Modified: Fri, 11 Dec 2026 23:56:10 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5ea73734f1a4c0331eed9b845b79b64af6e7437200a4d8495a432b17b8a5c248`  
		Last Modified: Fri, 11 Dec 2026 23:56:10 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fe72d1eb58b1ea83d8798996526c796852d12e8f50981ba75830bb0be856b810`  
		Last Modified: Fri, 11 Dec 2026 23:56:10 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:461d929ba5c54acfd9f310f7c39af9d17e2a2e2ade146acd55c6fd5841fc09f4`  
		Last Modified: Fri, 11 Dec 2026 23:56:27 GMT  
		Size: 241.3 MB (241274029 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cd7db85715401d51c79a2332aa5d44847141070d9daf212dc5531c4f2bcd54d2`  
		Last Modified: Fri, 11 Dec 2026 23:56:10 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:29-ea-2-jdk` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:eee90d444e6c0f6801e0aaa815aae11a14acc7f06cf3e9dc65c42419633abe10
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503242509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14a85694921d881025a3ea38d2d1453ef35a4c4927e35100dc48ef1e3c1d6c48`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 23:54:31 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 23:55:44 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:55:45 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 11 Dec 2026 23:55:51 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:55:52 GMT
ENV JAVA_VERSION=29-ea+2
# Fri, 11 Dec 2026 23:55:53 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_windows-x64_bin.zip
# Fri, 11 Dec 2026 23:55:54 GMT
ENV JAVA_SHA256=7c0611f4248c348fae683ccd9fc0caa1a472c80f749e535da3a6572290941fca
# Fri, 11 Dec 2026 23:56:23 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:56:24 GMT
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
	-	`sha256:36391b17f902718b9fef6973dbbe68c895455bc42853d969b06872aeaf06e356`  
		Last Modified: Fri, 11 Dec 2026 23:56:30 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5dd575cbb1f4109000182da89783969835e1f1ffa3e5ab8876bf25db25525247`  
		Last Modified: Fri, 11 Dec 2026 23:56:30 GMT  
		Size: 352.4 KB (352432 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:da13e8823651ce153a35a10ada81ea5e1ade90523a53a6058f8a8cb955449a46`  
		Last Modified: Fri, 11 Dec 2026 23:56:30 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ebb7afe892b636f1ad27cbd552c6428c13f3f6af85f8b6854f196cd5b6ec2bc`  
		Last Modified: Fri, 11 Dec 2026 23:56:31 GMT  
		Size: 292.1 KB (292122 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:735066c3e5b676e59fd0caccdf0824898bd09c9349da98269cdd7664ad877cb2`  
		Last Modified: Fri, 11 Dec 2026 23:56:29 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f67a198115b8ea8540b7ba7b86ca134f581a69997777025d03b809b9fbcb65a3`  
		Last Modified: Fri, 11 Dec 2026 23:56:29 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d8d9077c85836873824d6ba208ee04668a2ac1cef1a33e09c6766b5e2b214100`  
		Last Modified: Fri, 11 Dec 2026 23:56:28 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6e7ad3d0c0f33b5cb63856ae60c03fda5b2cc305102ce7cada473ee76acb008b`  
		Last Modified: Fri, 11 Dec 2026 23:56:45 GMT  
		Size: 241.2 MB (241227228 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f7ca4fd20ecf05e05562548556a1837a90fdec0f47f8790f393039bde5763189`  
		Last Modified: Fri, 11 Dec 2026 23:56:28 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
