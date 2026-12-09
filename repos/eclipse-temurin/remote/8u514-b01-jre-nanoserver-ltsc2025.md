## `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:9be780bd37ee43754a27a33c26c50f600a44acb9c30dba44de2491d2ccc66d68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:fea38cca727550b880d7df5849d2ca11773746e322f8bafab82c7c326c0039c6
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.7 MB (240684391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:541999ad5409646cd6ef8ee0e4d43415c9cc32e0c1d0851438cfb234d1ad9adc`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:08 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:56:09 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 08 Dec 2026 22:56:09 GMT
ENV JAVA_HOME=C:\openjdk-8
# Tue, 08 Dec 2026 22:56:10 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:56:18 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:56:19 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:56:27 GMT
COPY dir:96cc649d09d07492aeea9fff73c7de3bda12eb86fdba1c2490cec483cac5db23 in C:\openjdk-8 
# Tue, 08 Dec 2026 22:56:32 GMT
RUN echo Verifying install ...     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1350f809bc07d3b009710dd906aa49ea266af9aff33b84b4ec9dd6566a83bac7`  
		Last Modified: Tue, 08 Dec 2026 22:56:38 GMT  
		Size: 1.0 KB (1036 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bcefe74205cc122f6108aee1cdb400c4346a6966a4cb9d4f69ac823080971784`  
		Last Modified: Tue, 08 Dec 2026 22:56:38 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ef88fa4191e03699d710a617ffafec5620dedc027cccbef1a9b36a7f951476bf`  
		Last Modified: Tue, 08 Dec 2026 22:56:38 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:16f463aae868a194f7eb26154d9622b1f854e4e3940673b03f1f54052c7d51d2`  
		Last Modified: Tue, 08 Dec 2026 22:56:36 GMT  
		Size: 1.0 KB (1007 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:805a9bea1b120199133044c16f857f34eb17ca6a04eda09e762f03dbc0fbb6b2`  
		Last Modified: Tue, 08 Dec 2026 22:56:36 GMT  
		Size: 71.7 KB (71717 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:42b5464060a3775843e98ac70a4f9eab97d24084aca277af797b3952390a5214`  
		Last Modified: Tue, 08 Dec 2026 22:56:36 GMT  
		Size: 1.1 KB (1052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:96283dcf9d5c28656fa15e5bc0cc834a42030fce0337f5d202813957b66a7f2c`  
		Last Modified: Tue, 08 Dec 2026 22:56:40 GMT  
		Size: 40.0 MB (40024583 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a32f5893f0c1e39cc96d2905a8d6def133a979edcbddfabc9fe31959410806eb`  
		Last Modified: Tue, 08 Dec 2026 22:56:36 GMT  
		Size: 102.7 KB (102683 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
