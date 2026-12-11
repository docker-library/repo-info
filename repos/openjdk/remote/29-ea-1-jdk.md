## `openjdk:29-ea-1-jdk`

```console
$ docker pull openjdk@sha256:8aed33301f860de68336b6378eb206d86de9d17d5a20c59edb8e3c639416a6cb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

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

### `openjdk:29-ea-1-jdk` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:9200c4a16d84235a4dd5cbc900169ec02b2021c92995afd4b1e2862e95537b56
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659884542 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8fcbc5b5e8d41cf4d6461b26cfeb2147726248fd24c817baf08abfd741cfc50`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:36:16 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:45:30 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:45:31 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 11 Dec 2026 00:45:36 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:45:37 GMT
ENV JAVA_VERSION=29-ea+1
# Fri, 11 Dec 2026 00:45:38 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_windows-x64_bin.zip
# Fri, 11 Dec 2026 00:45:38 GMT
ENV JAVA_SHA256=b251b41282eefe9f7634a229a96416a186d0aec4049a6ea868ef970eb3df57bc
# Fri, 11 Dec 2026 00:46:19 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:46:19 GMT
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
	-	`sha256:f116baa07079418bb3931f1cea8ca1ee6d5ae031aebb9b2873fba7af5463d9c7`  
		Last Modified: Fri, 11 Dec 2026 00:37:17 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:643ca13bba4a16c1df310c0e2229330edf2e2e4051b9fa8187f178edf8695d52`  
		Last Modified: Fri, 11 Dec 2026 00:46:27 GMT  
		Size: 358.4 KB (358373 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:42b13ea54a6e64700cdd27fc066f51dfa8299dc9be71230289585ed3f2886547`  
		Last Modified: Fri, 11 Dec 2026 00:46:27 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:edac0c58363a6d9dc28f6bc0587531c0fa0db4ae8a10ed276787c42be631184c`  
		Last Modified: Fri, 11 Dec 2026 00:46:27 GMT  
		Size: 341.5 KB (341494 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:220dddef9274c83de1355f1c14b9d4936b94b17cb30274366f19f04e3cd65da5`  
		Last Modified: Fri, 11 Dec 2026 00:46:25 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c4c158758234fe93fef02bac2e12d75b16aad994a3ff3fdff41179b03a4c6c85`  
		Last Modified: Fri, 11 Dec 2026 00:46:25 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8ddf86904f4800fe46d9d0725b5ea7faf5f3498115f351d003c5679997da9bad`  
		Last Modified: Fri, 11 Dec 2026 00:46:25 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f3cf52c7e9f95d0804b3c2b124ddec325207b1e4f2fbf97f7cdb55cc8f937cf8`  
		Last Modified: Fri, 11 Dec 2026 00:46:41 GMT  
		Size: 241.3 MB (241307742 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:21bbe7cf4329972e52adac06e3cdb56ac8b90545a2e309d96777aea8ec7d0b5f`  
		Last Modified: Fri, 11 Dec 2026 00:46:25 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:29-ea-1-jdk` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:b0f50cf1272bf8bf8ac5abb824260bb1b2c865a0feef3e3cc8b5c34f0efbcac5
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503330212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c9ba74c1898c9fe487fd9e8b3a2f82581dbdf3b73c637cf3d110f874a7370e9`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:03 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 01:02:19 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:02:20 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 11 Dec 2026 01:02:25 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:02:26 GMT
ENV JAVA_VERSION=29-ea+1
# Fri, 11 Dec 2026 01:02:26 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_windows-x64_bin.zip
# Fri, 11 Dec 2026 01:02:27 GMT
ENV JAVA_SHA256=b251b41282eefe9f7634a229a96416a186d0aec4049a6ea868ef970eb3df57bc
# Fri, 11 Dec 2026 01:02:57 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:02:58 GMT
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
	-	`sha256:bf5792b8f92467f7c1346412e895eae6a03fd3389ce6e0d2ba6a7a1df84ebd7e`  
		Last Modified: Fri, 11 Dec 2026 00:37:06 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:781c5072075063cef3adaac1de66d4b1683da602812d871256c46a18b3d93c9e`  
		Last Modified: Fri, 11 Dec 2026 01:03:05 GMT  
		Size: 346.2 KB (346165 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ed1c9219e35e712e046d0325e65bdf2dc9cf6b5836bbe856fe0b7a68712ea8d2`  
		Last Modified: Fri, 11 Dec 2026 01:03:05 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f51fce1fa5fe41d85c090680d217fadbbec8a31876df32414fa117507598d0ec`  
		Last Modified: Fri, 11 Dec 2026 01:03:05 GMT  
		Size: 324.0 KB (323999 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b97b7f6154128119335f3b6e613d66d6e3f81499166fb0a56d8fb43f033c726d`  
		Last Modified: Fri, 11 Dec 2026 01:03:03 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8a90fb463ebe841b296462bced7bb6b387ec37341dba22838b5927a66991ff4b`  
		Last Modified: Fri, 11 Dec 2026 01:03:03 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1207609d461076ef7babe2e4f4b4b1e5d66d587b9c41e1687af007f55b7b8008`  
		Last Modified: Fri, 11 Dec 2026 01:03:03 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9689d745e295e4cb2f205ba3b3b967a80b0e0a769eeffa46fd362969df4c88c8`  
		Last Modified: Fri, 11 Dec 2026 01:03:18 GMT  
		Size: 241.3 MB (241289269 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:65db2a4572c4afa373d8c44e0688f81acd97777c9cb96b676fea951330981a99`  
		Last Modified: Fri, 11 Dec 2026 01:03:03 GMT  
		Size: 1.3 KB (1332 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
