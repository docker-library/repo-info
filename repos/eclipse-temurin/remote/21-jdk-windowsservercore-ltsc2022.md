## `eclipse-temurin:21-jdk-windowsservercore-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:9241591614a7cf1f4cd00dfe63ca9c80593651496c22bb917984fa69c9d43bbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:21-jdk-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:51981a55e3b17288cf0a82837eb177487abc8f29e8aa73cb0572cd25ad6ceb1f
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2643513181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d9cd2d340b1e8770925cb95cf6ca0debe3141634bf30f979ddc6aa08048ef3d`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:31 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:54:08 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 00:55:04 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_windows_hotspot_21.0.13.1_2.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_windows_hotspot_21.0.13.1_2.msi ;     Write-Host ('Verifying sha256 (24742e4539f122f0427e33b195c96c93a5369da1f5da95f642825ce3813ff815) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '24742e4539f122f0427e33b195c96c93a5369da1f5da95f642825ce3813ff815') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-21' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:55:14 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac --version'; javac --version;     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:55:14 GMT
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
	-	`sha256:979135006c52241c1fe4a37eacfe4e6831cb6c23c6c7051fd51e27aea2fa8801`  
		Last Modified: Fri, 11 Dec 2026 00:39:04 GMT  
		Size: 1.3 KB (1271 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e8d2f8c617239ae413ff996a5960b38e149dec88f95c2ae8bf3bbe88bd2677ac`  
		Last Modified: Fri, 11 Dec 2026 00:55:18 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:75aae2ac7bd2fdb8708f594918ed59440cde402749fa8f0608f369a3df93bda9`  
		Last Modified: Fri, 11 Dec 2026 00:55:35 GMT  
		Size: 381.8 MB (381806052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9f57bbbf49ae4f8defe784ff0bd7623466c8f94b9f4f2a4d78ff1c2e5a904826`  
		Last Modified: Fri, 11 Dec 2026 00:55:18 GMT  
		Size: 340.4 KB (340356 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:83e3733f39ec47eed5515d8077dfaea190c26d46a1d0e71864129855c6d41441`  
		Last Modified: Fri, 11 Dec 2026 00:55:18 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
