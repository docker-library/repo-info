## `openjdk:28-ea-26-jdk`

```console
$ docker pull openjdk@sha256:e936f85015ba978b6eb51c819caf4286a05fb8b5f8c6057de0a0c71ed64c02a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `openjdk:28-ea-26-jdk` - linux; amd64

```console
$ docker pull openjdk@sha256:ba99cc91ea0ec73da81ac74c0ce30d4f125c1d577aa35de678b9b367e30152bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.0 MB (321981353 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da4ebb5f16c1a67b9eca066b46d495cd515c334b118bbed8e4165da240496c6a`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:23 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:23 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:55 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:13 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Wed, 02 Dec 2026 20:11:13 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:11:13 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 20:11:13 GMT
ENV JAVA_VERSION=28-ea+26
# Wed, 02 Dec 2026 20:11:13 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Wed, 02 Dec 2026 20:11:13 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:50880b4e59f0c9db3459ff4297ad39a86b3a2ffbb51ea8e54537c260b83daa58`  
		Last Modified: Wed, 02 Dec 2026 19:53:34 GMT  
		Size: 37.7 MB (37655809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e3011941f9f5bdc2a6a8e5f0aee73ea5cbb5bacd61c933be27ea8ebd0d5052f`  
		Last Modified: Wed, 02 Dec 2026 20:11:38 GMT  
		Size: 39.7 MB (39701491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24abb74dce44dff2fbaef6f240b72e7ed1dde6385d8216c728314f7106e0066b`  
		Last Modified: Wed, 02 Dec 2026 20:11:43 GMT  
		Size: 244.6 MB (244624053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:1c38fe80deb55e24de555da72343c3a9aa1be8fb42306259ff4e996db9fe9ecd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:509e58041d1eaff2789aee22fac993b67a5fc85f04af05df1ee78b38ad8ccb1d`

```dockerfile
```

-	Layers:
	-	`sha256:43c640516adb872ec41badc64bffc46cd5f3c873ff5788a970aaa414247f8158`  
		Last Modified: Wed, 02 Dec 2026 20:11:36 GMT  
		Size: 2.4 MB (2378676 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6a2e5354d64a4554c6e57fc5c854aefa37e9c97b2cb415042ea6edc70e715e8`  
		Last Modified: Wed, 02 Dec 2026 20:11:36 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-26-jdk` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:4b835128b18a930fdbb32f6a83a4621684572c753ab5165c2b702f736d21143a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.5 MB (318517778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d29fecd87542e759bbe58d68a63d0151a43d43a4ba9f54b4e474b602c0d67666`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 02 Dec 2026 19:52:36 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:52:36 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:13 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:28 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Wed, 02 Dec 2026 20:09:28 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:09:28 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 20:09:28 GMT
ENV JAVA_VERSION=28-ea+26
# Wed, 02 Dec 2026 20:09:28 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Wed, 02 Dec 2026 20:09:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:815dd252e6cdf6fa8679f0d1961b6b6178ef991da42b1ae23fa0d63e28e615bc`  
		Last Modified: Wed, 02 Dec 2026 19:52:47 GMT  
		Size: 36.1 MB (36118361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17e4ff95804a67f3fd93f6b86783d6558da83054de41d87b3de8851255748d4e`  
		Last Modified: Wed, 02 Dec 2026 20:09:53 GMT  
		Size: 39.8 MB (39780502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29db4ce6ca3c8b2a30edc46873473f88e88e8d9dbe347787fd4c2358d4da4fcb`  
		Last Modified: Wed, 02 Dec 2026 20:09:58 GMT  
		Size: 242.6 MB (242618915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk` - unknown; unknown

```console
$ docker pull openjdk@sha256:ae436918c5701445a6d81a0f39ac54f1e2c3d8da701cbe6c2e78fdce798e7cba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f36e3d1c872ec9ccf197d489ffa9b0660daf640e4d6901a6433695dd3bc3a487`

```dockerfile
```

-	Layers:
	-	`sha256:350df605ea9fd7cde940b19aa2975dd0a48c4a6361aa90f562ef4a9e77355da3`  
		Last Modified: Wed, 02 Dec 2026 20:09:52 GMT  
		Size: 2.4 MB (2378204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e7592f6f779aae2f4571a30c3152d098780e1456019f3e8af6b62ef8d45476d`  
		Last Modified: Wed, 02 Dec 2026 20:09:52 GMT  
		Size: 18.7 KB (18679 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-26-jdk` - windows version 10.0.26100.33828; amd64

```console
$ docker pull openjdk@sha256:9a61a6655c9d862657f56d3cb49eea16eed0d5b30d6eead1731e2bd3f949acea
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2649046096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc9f20566b48a2312224f1d4af9479a83af2cdf311afc13d381df8a34f1d386b`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Mon, 30 Nov 2026 21:46:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 21:46:47 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:46:48 GMT
ENV JAVA_HOME=C:\openjdk-28
# Mon, 30 Nov 2026 21:46:53 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:46:54 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 21:46:54 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_windows-x64_bin.zip
# Mon, 30 Nov 2026 21:46:55 GMT
ENV JAVA_SHA256=ea4748c950c4d0d16bdb5044ab6a334f558c60ca19a479f6a761e261d7f6e147
# Mon, 30 Nov 2026 21:47:53 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:47:54 GMT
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
	-	`sha256:8e1254715229de8797b1b85fb65f93765347c01bf54b161bf2594dee3f3445b8`  
		Last Modified: Mon, 30 Nov 2026 21:48:00 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2ebd4ffc30f5d05bb8b81e466a795fd3566a4d5ab50d2028877da01c96ab7698`  
		Last Modified: Mon, 30 Nov 2026 21:48:00 GMT  
		Size: 379.5 KB (379509 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:de29506baa27f4a415ae3189f5d1f7737c72fea42b8bd25d682bc3e5b7c9ae2f`  
		Last Modified: Mon, 30 Nov 2026 21:48:00 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:884077788fe98f507bcff75c1ecd3a5ff17e5bfd35f5562b01910135770f0ac5`  
		Last Modified: Mon, 30 Nov 2026 21:48:00 GMT  
		Size: 360.5 KB (360467 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:28842828c55e3ca8ce69b89fa5ea9d397561934dead6f0f8ebd579247bc5dc61`  
		Last Modified: Mon, 30 Nov 2026 21:47:58 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9df1977deb9468362fb7468fe855019245b3af630230274dae5306a4a4bb894d`  
		Last Modified: Mon, 30 Nov 2026 21:47:58 GMT  
		Size: 1.3 KB (1347 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c9ac68b1156805d2b88dd7debc2808cec40445eaf728aa342faaea1474bf2e3d`  
		Last Modified: Mon, 30 Nov 2026 21:47:58 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:081da2a3400f613f4909d2e7caf19d461ffd09dcc5ff38dc17a000ba3b667a76`  
		Last Modified: Mon, 30 Nov 2026 21:48:15 GMT  
		Size: 241.2 MB (241230674 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1b004cae3601577fd5d7e88b7676119c42dc702ebb6a592b6ae8e6d5f5096810`  
		Last Modified: Mon, 30 Nov 2026 21:47:58 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-26-jdk` - windows version 10.0.20348.5873; amd64

```console
$ docker pull openjdk@sha256:a2549c00205ab4acac74610f847bfc676635cbcfde4bbb60d9ea4bc2fbf49cfa
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2488010290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1ef4cb21b4bb0a1d7fb861086c68ce020e662cc6fd00342a3c6d418b73c8b62`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Mon, 30 Nov 2026 21:47:54 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 21:48:59 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:49:01 GMT
ENV JAVA_HOME=C:\openjdk-28
# Mon, 30 Nov 2026 21:49:09 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:49:10 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 21:49:11 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_windows-x64_bin.zip
# Mon, 30 Nov 2026 21:49:13 GMT
ENV JAVA_SHA256=ea4748c950c4d0d16bdb5044ab6a334f558c60ca19a479f6a761e261d7f6e147
# Mon, 30 Nov 2026 21:51:15 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:51:16 GMT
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
	-	`sha256:8acf81318b4f124bee5a6ae4070cf9c60ead4b0c7b4e83b2ba214524508b32aa`  
		Last Modified: Mon, 30 Nov 2026 21:51:31 GMT  
		Size: 1.3 KB (1333 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:851f1cf9637023a463e63e44a89dc62ea99d3ca4b55c5160a823c21f340dfb13`  
		Last Modified: Mon, 30 Nov 2026 21:51:31 GMT  
		Size: 362.0 KB (361986 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:000835169995339672184dff48f2bd64778d32e5228d6e9c430ea4e1e90be3ab`  
		Last Modified: Mon, 30 Nov 2026 21:51:31 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0ae211694b323b0cfc18c193062b1eb16eedc9f1162fb4658714aa827202d683`  
		Last Modified: Mon, 30 Nov 2026 21:51:31 GMT  
		Size: 339.3 KB (339306 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ca667d9f5df763b7ff943d0d75a6c744f0dac2030907979e537e235f8662fdd`  
		Last Modified: Mon, 30 Nov 2026 21:51:29 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:936abad81a504d97c07c0058651eba1d9657fff5166db216ba17d90fe807fb29`  
		Last Modified: Mon, 30 Nov 2026 21:51:29 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bfa8f6bfcf496ec67996e39f2563e15fdd412e0429baa7361c674c719c50578b`  
		Last Modified: Mon, 30 Nov 2026 21:51:29 GMT  
		Size: 1.3 KB (1336 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:08bd46a7de60b3ec1326428056f51984d962333c7772238b51ed59a7782dc479`  
		Last Modified: Mon, 30 Nov 2026 21:51:46 GMT  
		Size: 241.2 MB (241210410 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4278973d3ea4bb9cbfedc8ae93a1013a06230532197cc343147a18e76d576883`  
		Last Modified: Mon, 30 Nov 2026 21:51:29 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
