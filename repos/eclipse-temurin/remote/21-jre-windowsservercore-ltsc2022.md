## `eclipse-temurin:21-jre-windowsservercore-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:ca6ccfcc1bff818e34c4605bffd6f6ddedc67c5b7a225f244901b964c3b9df44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:21-jre-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:e69dd161581416373834731edc072d36b5db42162a3ca73a96281a7d415a988c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2345698212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53fae6cbfc2d4b6fb1769572e0d0290a440b65753618beb6974a62ce42f0c9c5`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:08:47 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:18:22 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 22:18:45 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_windows_hotspot_21.0.13.1_2.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_windows_hotspot_21.0.13.1_2.msi ;     Write-Host ('Verifying sha256 (edd761b200d7896fc40382bc14c3e077c3d4d3011682157d4db6f487e2bce081) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne 'edd761b200d7896fc40382bc14c3e077c3d4d3011682157d4db6f487e2bce081') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-21' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Tue, 08 Dec 2026 22:18:51 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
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
	-	`sha256:f858d698ec269e8d8cb6d5f79a1b131c634098d830f642f45aa112e5fdeedaa5`  
		Last Modified: Tue, 08 Dec 2026 22:11:24 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5f5a15b4e8b8cbad197c183249f02396050aaf09e637d96cc0895ea87bd0268d`  
		Last Modified: Tue, 08 Dec 2026 22:18:55 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e2ba32292befb8e7cb6508a0555b02327155d56de3fb38d4c9f9da687f6a972`  
		Last Modified: Tue, 08 Dec 2026 22:19:02 GMT  
		Size: 84.1 MB (84078542 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:202084457f59de4540871e8057c3eaa726de594e534b99194fa83c20b080abd3`  
		Last Modified: Tue, 08 Dec 2026 22:18:55 GMT  
		Size: 339.0 KB (339018 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
