## `eclipse-temurin:25-jdk-windowsservercore-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:181ae61e41decc30c8f535f22bb2d2591be2d6dd858093f9ce7eea417b7ab340
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:25-jdk-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:487567690e6d86b0031d39916cf2e09f6299a4ddaa098599dd8539b5fe95ee84
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2515738902 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ce0591fd05254dbcf8cf0b1af4629494da83eb5b44a77f5fdfdcb710500cddc`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:08:43 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:18:44 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 08 Dec 2026 22:19:09 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_windows_hotspot_25.0.5.1_2.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_windows_hotspot_25.0.5.1_2.msi ;     Write-Host ('Verifying sha256 (26599896b3fba3e3017c2e823a3fbb286a8a7b8a76f7dd05069e1a731f514513) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '26599896b3fba3e3017c2e823a3fbb286a8a7b8a76f7dd05069e1a731f514513') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-25' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Tue, 08 Dec 2026 22:19:14 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac --version'; javac --version;     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:19:15 GMT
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
	-	`sha256:638ec4d3eb1a8b646ce2d62321ac5afed7ccb2fb70858358266702e0040e00d0`  
		Last Modified: Tue, 08 Dec 2026 22:19:19 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:09e9bdc19464e2af82f072688c3891e687160ee10bc1ee031a87a14328c32e5d`  
		Last Modified: Tue, 08 Dec 2026 22:19:34 GMT  
		Size: 254.1 MB (254116193 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3bab4b3bf41da6a13396dd0e8a754b2326cd76ddb2124043d69c4746a24440d5`  
		Last Modified: Tue, 08 Dec 2026 22:19:19 GMT  
		Size: 340.7 KB (340714 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e13ab8ecde2216a28e9505e95acbfe0b9e2dc30f8a7c70e256a5da52d0ba7e17`  
		Last Modified: Tue, 08 Dec 2026 22:19:19 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
