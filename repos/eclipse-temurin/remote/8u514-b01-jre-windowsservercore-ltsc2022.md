## `eclipse-temurin:8u514-b01-jre-windowsservercore-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:3606da51e00b23cffbc19f146483814813f83630d92943670bb8569ddffcbbf5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:8u514-b01-jre-windowsservercore-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:967e88893e4bacd25ec4784f490d307a63b8866591d0c1701bf4e1483ed66513
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2318466378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af2e7ab062e79039643ca815381721ef8337d37336611099963cda29bc0cc104`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Mon, 30 Nov 2026 19:44:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 19:44:44 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:46:20 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_windows_hotspot_8u514b01.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_windows_hotspot_8u514b01.msi ;     Write-Host ('Verifying sha256 (595e113a6e208b032c092c23c5527fc811ba9cf7e7d5fe61184ec7a163a305bc) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '595e113a6e208b032c092c23c5527fc811ba9cf7e7d5fe61184ec7a163a305bc') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-8' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Mon, 30 Nov 2026 19:46:27 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'java -version'; java -version;         Write-Host 'Complete.'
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
	-	`sha256:989d90fd08ce7cec1f21406109d38096b45e00ad7630541d55c4d45854528c01`  
		Last Modified: Mon, 30 Nov 2026 19:46:32 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e6951c40be31f1d9c2c45b67862e23cf856d86137824e8786c443c4cb00c5bdb`  
		Last Modified: Mon, 30 Nov 2026 19:46:32 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58f4727ca7408e0156eda5fdefc311aa793d98b0ed625a59f227fd8367537813`  
		Last Modified: Mon, 30 Nov 2026 19:46:36 GMT  
		Size: 72.1 MB (72052383 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a93a55119637685320a2f5dddd3e3d4d92fd00225e36293ba96f3c5fceea533e`  
		Last Modified: Mon, 30 Nov 2026 19:46:32 GMT  
		Size: 320.7 KB (320669 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
