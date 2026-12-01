## `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:7b8eccc5885fafa743934418d274b08da92f83fe0081349102e11acc6e478423
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:44f28b4a8b64dd78e7306a1f53160a1ee416c686fdef0db92692fce3b06940a7
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.4 MB (228439374 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d26fc64901371ff5b273ce22ea3758ae3f7287252a992a1a156584c277ebe8d6`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Mon, 30 Nov 2026 20:11:54 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:11:55 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 20:11:56 GMT
ENV JAVA_HOME=C:\openjdk-8
# Mon, 30 Nov 2026 20:11:56 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:12:08 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:12:09 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:54 GMT
COPY dir:6d3980a5bf70eb71b97d122da163340862030eeaf63240d1bc6d3d4a116d5319 in C:\openjdk-8 
# Mon, 30 Nov 2026 20:12:58 GMT
RUN echo Verifying install ...     && echo javac -version && javac -version     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:533f90db12914056d2c2d338afdeb6ce815e38f2a5fdf28be8b9614e39964ffc`  
		Last Modified: Fri, 13 Nov 2026 18:24:32 GMT  
		Size: 126.3 MB (126273899 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f6bde722c83ecba70dbabe4b56dd6032707edc0653649e7212199365510261c1`  
		Last Modified: Mon, 30 Nov 2026 20:13:04 GMT  
		Size: 1.1 KB (1082 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:39f816b026272117356c65dbdb0eb90c8cba08fcc6edea2f11b7c842f85459b1`  
		Last Modified: Mon, 30 Nov 2026 20:13:04 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b7e5aeab3f30f9d1e03967de279969e858c7b0946d4c471f001ca51d14b1db6f`  
		Last Modified: Mon, 30 Nov 2026 20:13:04 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:54fb82655329780b89a8cefa8e37c8677c821d779a353f4f005914e782f25ecf`  
		Last Modified: Mon, 30 Nov 2026 20:13:02 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8892f3049d044ea0e19f746cf6ec4c7f041c06dce33fa6ceb7f97cff45c4f9f7`  
		Last Modified: Mon, 30 Nov 2026 20:13:02 GMT  
		Size: 85.3 KB (85321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:406718b12881122a004d82c08eb70e2502c50a644245bcc9e2162930a7568daa`  
		Last Modified: Mon, 30 Nov 2026 20:13:02 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1e25949e9190dcdec299f901dce74a90a45362493ac0660becb04f839aa21ba7`  
		Last Modified: Mon, 30 Nov 2026 20:13:09 GMT  
		Size: 102.0 MB (101980777 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2c95694b22785442039472ca872ca9fdc45dd4dc57c2f7f992feca7b03ebe663`  
		Last Modified: Mon, 30 Nov 2026 20:13:02 GMT  
		Size: 94.1 KB (94066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
