## `openjdk:29-ea-2-jdk`

```console
$ docker pull openjdk@sha256:f8121039518a07e988eef85a5d9b234dcf6889905d6677021a41f0fe51fe771d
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
$ docker pull openjdk@sha256:bf550f753f85a5c68662be3c152e485e4f088eb842794cc47f4e00da2a142565
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322081818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0c487d25678886a37a63d069c538198126da3c17590825e3a146e5d29ecad42`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:30 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:30 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:42 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:56 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Mon, 14 Dec 2026 22:10:56 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:10:56 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:10:56 GMT
ENV JAVA_VERSION=29-ea+2
# Mon, 14 Dec 2026 22:10:56 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:10:56 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0bd7b6466723e6a788be5c59fbd0a8c6559c0ce577b80ade61c8d245e3b2553f`  
		Last Modified: Mon, 14 Dec 2026 21:42:41 GMT  
		Size: 37.7 MB (37670539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e028917e66be30c63bdc42b6dedc58a27e579d8db9e3b369c146893a0dc67efe`  
		Last Modified: Mon, 14 Dec 2026 22:11:23 GMT  
		Size: 39.7 MB (39717468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fa8925947cb09c9b0dfe6ae38274ef1c8620dea80a485ded7d046ec3b6477e3`  
		Last Modified: Mon, 14 Dec 2026 22:11:26 GMT  
		Size: 244.7 MB (244693811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:ecffffb40e8db50b1215bc88f0809eb3e908c3568857ae6fa6fd9ecccd7cdbc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397147 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e19915801430d5fd05f22d7995c560585538e68bb1242f0017b2b871b176695`

```dockerfile
```

-	Layers:
	-	`sha256:f6a044f363c1d7492275d241a00aa254bd8d7e56fb71e6406e67e2b9e77d861c`  
		Last Modified: Mon, 14 Dec 2026 22:11:21 GMT  
		Size: 2.4 MB (2378708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3feffb1a479c40fb8232efcf1730e992f3889076f184e9dc967025314951ba4d`  
		Last Modified: Mon, 14 Dec 2026 22:11:20 GMT  
		Size: 18.4 KB (18439 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:3d3f2655199b9af14fb22335d332574a42085c7f2dac3bf39d232bb062677d1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318623781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:20416f179022810cbacc3b689dd7a47ce2d98b1d4b4ef3ce0988311bae89a327`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:37:46 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:37:46 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:15 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:28 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Mon, 14 Dec 2026 22:10:28 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:10:28 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:10:28 GMT
ENV JAVA_VERSION=29-ea+2
# Mon, 14 Dec 2026 22:10:28 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:10:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9bc4e977147c937f2dade90238abaa95c7eb9dc4003f7c5bdace1243d9fe6d1c`  
		Last Modified: Mon, 14 Dec 2026 21:37:56 GMT  
		Size: 36.1 MB (36132588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:870adff32a1ea2d99fa2af7b40d7171eb087b3ccb4fd1fef21a138ed4e12de20`  
		Last Modified: Mon, 14 Dec 2026 22:10:54 GMT  
		Size: 39.8 MB (39775521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9466704e9d2157a8cf320e3f878cda391176864a40de474fee44c01fc46d212f`  
		Last Modified: Mon, 14 Dec 2026 22:10:58 GMT  
		Size: 242.7 MB (242715672 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:bc5169584250a047d85cfb3dfd3df9b61b45a11fd8c1e2f879aacd4acacf3b80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82d86d1145b9b4e8a299403d5388f7a804d18cb78e9a29e74bf2e3fd1efe4a73`

```dockerfile
```

-	Layers:
	-	`sha256:29b721683aea639bcd44df0a8dd8ca7ef7096dd5435ff5db2d2851c6b8de1525`  
		Last Modified: Mon, 14 Dec 2026 22:10:53 GMT  
		Size: 2.4 MB (2378236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0edce94765985be5c02518c15a56c3d259da414912a02597c3eb83d146d9add1`  
		Last Modified: Mon, 14 Dec 2026 22:10:52 GMT  
		Size: 18.7 KB (18654 bytes)  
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
