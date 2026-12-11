## `eclipse-temurin:25-jre-windowsservercore`

```console
$ docker pull eclipse-temurin@sha256:93f597283c48feefc1ad8932d5b2af260f690881cc17c64b4738cec7454aa2d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:25-jre-windowsservercore` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:2ace985a659ec13fa400152cd6520bf73df1bb0dbd8ee383d4c2c211c4c5b2d3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2519638010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd948609d35cd580f56b52509fec3cd2e63d81bfe7f99f0203a608a85d1822ef`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:07 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:42:27 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 11 Dec 2026 00:42:43 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_x64_windows_hotspot_25.0.5.1_2.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_x64_windows_hotspot_25.0.5.1_2.msi ;     Write-Host ('Verifying sha256 (914d00e351269a6f252cc12d938a7c1ce57352e856f7170f13a60145f5914fc6) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '914d00e351269a6f252cc12d938a7c1ce57352e856f7170f13a60145f5914fc6') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-25' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:42:49 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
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
	-	`sha256:1a7faddcced5aa6e4921f779be01ab31c6e2c2e5ec2c09ebe7de5bde79e6b71a`  
		Last Modified: Fri, 11 Dec 2026 00:36:39 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6ace22ce3a0a2944ba05098cfb727bfc6ab65096a6de6d08c889df0ecae59d00`  
		Last Modified: Fri, 11 Dec 2026 00:42:53 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:44936a691383ba0e29aafe413f6d460579cd3a8da71b4cb28fa20c812cac8605`  
		Last Modified: Fri, 11 Dec 2026 00:43:02 GMT  
		Size: 101.4 MB (101412806 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8e0752f17225b7fa1443cb00da49a67628ea5c7b3500d869f5f15d615b7de30b`  
		Last Modified: Fri, 11 Dec 2026 00:42:53 GMT  
		Size: 353.4 KB (353384 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:25-jre-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:b5ad187737fea65e7d6acd327d6a42612fa98d24fcaa454b2b396a9f608dd15f
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2363113372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5943bf14cd30ce31d3d30eee24806a01637e95e2662d03c2179d9bdd7453695c`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:36:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:55:17 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 11 Dec 2026 00:55:33 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_x64_windows_hotspot_25.0.5.1_2.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_x64_windows_hotspot_25.0.5.1_2.msi ;     Write-Host ('Verifying sha256 (914d00e351269a6f252cc12d938a7c1ce57352e856f7170f13a60145f5914fc6) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '914d00e351269a6f252cc12d938a7c1ce57352e856f7170f13a60145f5914fc6') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-25' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:55:40 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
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
	-	`sha256:b6ceaf2e713f8a49d81aba527b9c749d072f005530b8c79a5b7baf4d489be805`  
		Last Modified: Fri, 11 Dec 2026 00:40:52 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3fd5380ac129a2131282d0078e220920e649f84eb6fa941a1f45c100123ed968`  
		Last Modified: Fri, 11 Dec 2026 00:55:44 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a48a64e79c0a30fca0188e966056a6f6cb4f54c6bf9dd8b001c108287f338d5b`  
		Last Modified: Fri, 11 Dec 2026 00:55:53 GMT  
		Size: 101.4 MB (101406966 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b73c7f0be574544825993623048ec6f17e745e9a72657d31990d99c7c0ba55f5`  
		Last Modified: Fri, 11 Dec 2026 00:55:44 GMT  
		Size: 340.9 KB (340880 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
