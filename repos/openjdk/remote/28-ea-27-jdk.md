## `openjdk:28-ea-27-jdk`

```console
$ docker pull openjdk@sha256:32695582d18f93c96c241aa6ca3a886b0ae56974202ef339082b4d04c9a9a9be
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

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

### `openjdk:28-ea-27-jdk` - windows version 10.0.26100.34029; amd64

```console
$ docker pull openjdk@sha256:d24420dc8fbe53053ac37a6531dbb629056b804813c0c209ac3be56b5a331744
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659490541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7029b50bf46210493f3846c68dcd634c2dbd336eb022d3c5d45da6194988d5a7`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:27 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:21:15 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:21:16 GMT
ENV JAVA_HOME=C:\openjdk-28
# Tue, 08 Dec 2026 22:21:21 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:21:21 GMT
ENV JAVA_VERSION=28-ea+27
# Tue, 08 Dec 2026 22:21:22 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_windows-x64_bin.zip
# Tue, 08 Dec 2026 22:21:22 GMT
ENV JAVA_SHA256=2005a92b1366dcccd9eca11a37a00b620aca60f64e52bb3a97421ed145829109
# Tue, 08 Dec 2026 22:21:44 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:21:44 GMT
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
	-	`sha256:ca3f218ef2a50d427a02714e5a244bff895c06178f14c71ebcb977f4d3e51da5`  
		Last Modified: Tue, 08 Dec 2026 22:13:09 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:10de009e033e1883f02d926ddb3c984a9b9863c9d307650200b0a7470e51ba57`  
		Last Modified: Tue, 08 Dec 2026 22:21:50 GMT  
		Size: 360.9 KB (360903 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9456e391b4e54fe0178837d8016c7665597d8244c5575813a54f5d48bfd20697`  
		Last Modified: Tue, 08 Dec 2026 22:21:50 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c0956cf32104291afe1730b38b8623e14d383c0e52acf9947e0383d0aaf4ca00`  
		Last Modified: Tue, 08 Dec 2026 22:21:50 GMT  
		Size: 343.2 KB (343233 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:350690a8f28e9acbe4800d1f70f0411beb38cd2095a2420a9ca545ffd5655f20`  
		Last Modified: Tue, 08 Dec 2026 22:21:48 GMT  
		Size: 1.3 KB (1263 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a30820d5ad32509dfacedcd315225b18c63d7a933f89d242db9e3f8556fec13e`  
		Last Modified: Tue, 08 Dec 2026 22:21:48 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6bb3d31c09646ac7178d62797f4d31df68e8fc174fcff09a0f1e1f1bf51fe2f0`  
		Last Modified: Tue, 08 Dec 2026 22:21:48 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:61fa730893b7d5b6382e4fce5018f11490e0644aa21496ff98e3f3dfc3e2cff2`  
		Last Modified: Tue, 08 Dec 2026 22:22:02 GMT  
		Size: 241.2 MB (241222326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:56fc36e8053fd9417fa4d9d5a621c93165cff65df01a6a5ab96d1b9563e6fc3e`  
		Last Modified: Tue, 08 Dec 2026 22:21:48 GMT  
		Size: 1.3 KB (1279 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-27-jdk` - windows version 10.0.20348.6016; amd64

```console
$ docker pull openjdk@sha256:1e64ef8fa4b828f432cdab384d944ae455cb61f0f476434efe313a3e66e656de
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503184872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2507d7cfc928799b31cbd484d38e4659d26e8d2f1f1e6cb409ae40538f27037d`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:08:43 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:52:31 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:52:32 GMT
ENV JAVA_HOME=C:\openjdk-28
# Tue, 08 Dec 2026 22:52:37 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:52:38 GMT
ENV JAVA_VERSION=28-ea+27
# Tue, 08 Dec 2026 22:52:39 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_windows-x64_bin.zip
# Tue, 08 Dec 2026 22:52:39 GMT
ENV JAVA_SHA256=2005a92b1366dcccd9eca11a37a00b620aca60f64e52bb3a97421ed145829109
# Tue, 08 Dec 2026 22:53:04 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:53:04 GMT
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
	-	`sha256:61df3456e4ec0b59b139a3001a63d9434b7081558eeefec81c99bae3b3e32335`  
		Last Modified: Tue, 08 Dec 2026 22:11:41 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:89e750a4607e562b811517cdcbe080fca43ea87f91e7a1e38514f6f1ecd8acde`  
		Last Modified: Tue, 08 Dec 2026 22:53:10 GMT  
		Size: 351.5 KB (351456 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a3174f71430f2fd1432b8d75179c0f7252e1495db578dd21dd4f5b25cd1878cb`  
		Last Modified: Tue, 08 Dec 2026 22:53:10 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:67311fb3c3d2fbbfa9129f1401d3cabca33fc21956989d67cbdd0076860cc205`  
		Last Modified: Tue, 08 Dec 2026 22:53:10 GMT  
		Size: 326.1 KB (326129 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58ed9fa32495e7bd4dc9b963aac26c8ba866662e1de069350f529ecd2c67ada3`  
		Last Modified: Tue, 08 Dec 2026 22:53:09 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:696e2a9154911eb5409bc5c68dc4737f70e7f420f49359d3e92c75b3ca49826b`  
		Last Modified: Tue, 08 Dec 2026 22:53:09 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aa015c18531050806a4b8910b90724748bc319476d61a1fedad00110178a2914`  
		Last Modified: Tue, 08 Dec 2026 22:53:09 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:230cde904183fe4c62663108b005d7a28ab4f0da1306e0d967b2b15b047732d6`  
		Last Modified: Tue, 08 Dec 2026 22:53:25 GMT  
		Size: 241.2 MB (241221355 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:99ebc9dfd678b4b974650368c1193a8b8a51713e12deeb67b0621af4cf9d8fde`  
		Last Modified: Tue, 08 Dec 2026 22:53:09 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
