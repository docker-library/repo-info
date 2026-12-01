## `eclipse-temurin:11-jdk-windowsservercore`

```console
$ docker pull eclipse-temurin@sha256:2d52391ca40aeceeb03df38be76f678466b2896ece68ecb168e29d6ac3ba8c05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:11-jdk-windowsservercore` - windows version 10.0.26100.33828; amd64

```console
$ docker pull eclipse-temurin@sha256:aa3cc659d9613e426981300f5f3669713d538c5105a5004415f4a37c88cbf083
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 GB (2777377399 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee11fbe5c308c5f92b577c2a8ef57f6819e7fc4734fa612772d4e7a080bdc8b`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Mon, 30 Nov 2026 19:44:19 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 19:44:21 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 19:45:40 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_windows_hotspot_11.0.33.1_1.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_windows_hotspot_11.0.33.1_1.msi ;     Write-Host ('Verifying sha256 (d915e54159eff1a3bcc42ceb40509fe97c28e4d2012fef8e8b555deb8c708350) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne 'd915e54159eff1a3bcc42ceb40509fe97c28e4d2012fef8e8b555deb8c708350') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-11' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Mon, 30 Nov 2026 19:45:46 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac --version'; javac --version;     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
# Mon, 30 Nov 2026 19:45:47 GMT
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
	-	`sha256:a2ee4317712111b03c9bbeb8a3951d2ccabec1b7cce34eba6d14e3552485164d`  
		Last Modified: Mon, 30 Nov 2026 19:45:52 GMT  
		Size: 1.3 KB (1300 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fbeb7289cce67d42aa03d843d8dfd16b8ab256978b2ecc568c048c0212b668b5`  
		Last Modified: Mon, 30 Nov 2026 19:45:52 GMT  
		Size: 1.3 KB (1300 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a4c462c6b044052383562d757a07020bbd9f79939d96496d6965c7d48bb2e4f3`  
		Last Modified: Mon, 30 Nov 2026 19:46:08 GMT  
		Size: 370.0 MB (369974089 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5cda906953499209ff4705ff962477981e2ef91020c3d517f209e1e07105b02c`  
		Last Modified: Mon, 30 Nov 2026 19:45:52 GMT  
		Size: 331.7 KB (331728 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b91d533e3bda3ea899660b4bf5c3fa2ec3743810b4cace7b042a542c0613a779`  
		Last Modified: Mon, 30 Nov 2026 19:45:52 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:11-jdk-windowsservercore` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:0769a511abf71a1fee6f865aedb5d6491c9ec4cd38bbbe6d37e9f88252b595bc
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2616371355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cebe391c6f5db71bb34ab673cd8d37276a3ac9b832bed5bb4cb5955c0aabd21b`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Mon, 30 Nov 2026 19:44:51 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 19:44:52 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 19:47:36 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_windows_hotspot_11.0.33.1_1.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_windows_hotspot_11.0.33.1_1.msi ;     Write-Host ('Verifying sha256 (d915e54159eff1a3bcc42ceb40509fe97c28e4d2012fef8e8b555deb8c708350) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne 'd915e54159eff1a3bcc42ceb40509fe97c28e4d2012fef8e8b555deb8c708350') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-11' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Mon, 30 Nov 2026 19:47:43 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac --version'; javac --version;     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
# Mon, 30 Nov 2026 19:47:43 GMT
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
	-	`sha256:7dc1eb100913cc597c973eed2f37756448eb82914d86254979dcbe5ca0dbc86a`  
		Last Modified: Mon, 30 Nov 2026 19:47:48 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:60c93e5da2c9d51fbb3e376d51c6889f679bd82df79516a5e2fc716db48875a0`  
		Last Modified: Mon, 30 Nov 2026 19:47:48 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e5257e867439b80bf39adf1ec15872271e87c77eac120371ba5f6267ffd12c60`  
		Last Modified: Mon, 30 Nov 2026 19:48:04 GMT  
		Size: 370.0 MB (369956006 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b868a0c27979cbbed8ad0a3e51714d5b15348516533850bd02c5efca9c25b75`  
		Last Modified: Mon, 30 Nov 2026 19:47:48 GMT  
		Size: 320.7 KB (320710 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e55de4db9d2e905ade8b12793285d088df5c0b330f8d9258f9c6c7402b41e728`  
		Last Modified: Mon, 30 Nov 2026 19:47:48 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
