## `eclipse-temurin:17-jdk-windowsservercore-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:a68b92d27f4d357bb2841cded3bea777872c7d455042fec5c75d84c46f8663b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:17-jdk-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:157aaadd8c0501a2eec13617ffcbbffd8a8db8c96cac56fc76012cde294d9414
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2618307066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:562788cc0ba09aab90ea339bf213b806ac13924d8620936a6e6ec921feae3b86`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:36:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:53:41 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Fri, 11 Dec 2026 00:54:31 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_windows_hotspot_17.0.21.1_2.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_windows_hotspot_17.0.21.1_2.msi ;     Write-Host ('Verifying sha256 (28ef9ba7e252c9b16534694a070e0810fdcc7cdb26b72e7b1663c42f6453d45d) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '28ef9ba7e252c9b16534694a070e0810fdcc7cdb26b72e7b1663c42f6453d45d') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-17' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:54:39 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac --version'; javac --version;     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:54:40 GMT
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
	-	`sha256:b6ceaf2e713f8a49d81aba527b9c749d072f005530b8c79a5b7baf4d489be805`  
		Last Modified: Fri, 11 Dec 2026 00:40:52 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e4172d13d6b629e4a70e08b1e829a4136f7e3e66b92b47c820ccbc7a8ef6cff6`  
		Last Modified: Fri, 11 Dec 2026 00:54:44 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2a8d5232bd949c023f96d72ce5a5553fa021e4804d2ea7434cba9a21165de30e`  
		Last Modified: Fri, 11 Dec 2026 00:55:01 GMT  
		Size: 356.6 MB (356601841 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8c4e3d359587597bad8652fb02044ba20944dfe3f4d62f3d70221c45d0fdaafb`  
		Last Modified: Fri, 11 Dec 2026 00:54:44 GMT  
		Size: 338.4 KB (338409 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:07782f156b8e083a4f06fd6f6b60a9382782407cbd0dc5db51c8d26f12533723`  
		Last Modified: Fri, 11 Dec 2026 00:54:44 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
