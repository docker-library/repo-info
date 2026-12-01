## `eclipse-temurin:27-jdk-windowsservercore-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:da74b8440ae533d0e1c6603b2676bb07d4eed2b5eef01c538c37d3e804f56c49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:27-jdk-windowsservercore-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:d126a9228f3fd0478c41fe9fb6cfedaa227670820f643891d5f748b32dfc3aa5
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503320339 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2289188136d1f1e00aa13fbfe26dca244649b6a6d04e15db836b2d276f0dd75b`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Mon, 30 Nov 2026 19:56:25 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 19:56:26 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 30 Nov 2026 19:58:46 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_windows_hotspot_27.0.1.1_4.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_windows_hotspot_27.0.1.1_4.msi ;     Write-Host ('Verifying sha256 (239ca99288443a844857fa06f61a4723297e1b89f060e7c1b79aca3b0f63f5ae) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '239ca99288443a844857fa06f61a4723297e1b89f060e7c1b79aca3b0f63f5ae') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-27' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Mon, 30 Nov 2026 19:58:56 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac --version'; javac --version;     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
# Mon, 30 Nov 2026 19:58:57 GMT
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
	-	`sha256:03af9c44295f1004d9e9c02c40af5bb4e7844e6fad80e9e035de383e43deb089`  
		Last Modified: Mon, 30 Nov 2026 19:59:01 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c371eb53843e081529a25a8a7cef9cafbbc002452b620f221471cb7a8691be46`  
		Last Modified: Mon, 30 Nov 2026 19:59:01 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66c1c3731846a3034e66b0eaea7f8cfa086259c8fe3ee2903b02144d1cc9763b`  
		Last Modified: Mon, 30 Nov 2026 19:59:16 GMT  
		Size: 256.9 MB (256905204 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:30f6c082729f11c34fdb67d75303e07cb74985625117adeb870a782c82fd9add`  
		Last Modified: Mon, 30 Nov 2026 19:59:02 GMT  
		Size: 320.5 KB (320501 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cc26edc55f689e5e4bf2901162af6f26e18ccca9f0f557e4438f329a68583bb0`  
		Last Modified: Mon, 30 Nov 2026 19:59:01 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
