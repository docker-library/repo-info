## `eclipse-temurin:11-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:183d4647c11a477538c6971c85f12751575dbdaf3aeb0c655b1ab4d614a412e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:11-jre-nanoserver` - windows version 10.0.26100.33828; amd64

```console
$ docker pull eclipse-temurin@sha256:22db64092e9d46a1fa140d7aa0e7a740266b9001261b2ac93815ac14bc6dc897
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.1 MB (244143977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8196cde8455332feec9dc4ae6fb31cb930a891abe23418f83e1d0ce21597f689`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 11 Nov 2026 22:43:48 GMT
RUN Apply image 10.0.26100.33828
# Mon, 30 Nov 2026 20:11:46 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:11:46 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 20:11:47 GMT
ENV JAVA_HOME=C:\openjdk-11
# Mon, 30 Nov 2026 20:11:47 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:11:54 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:11:54 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:05 GMT
COPY dir:dc2eee05edce7996ea06c71c885c9c89788f33ff00796b939be3aae815c5118a in C:\openjdk-11 
# Mon, 30 Nov 2026 20:12:07 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:6ba6a8d6630dc641648821a651879fd111e21b736d72f09f1eabafe7a0e18a9a`  
		Last Modified: Fri, 13 Nov 2026 21:31:52 GMT  
		Size: 200.2 MB (200239817 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:21c9478f34e5b7fc1cbb9df969ca964d376e118c9b88ecef0c1a5efde9358eb4`  
		Last Modified: Mon, 30 Nov 2026 20:12:13 GMT  
		Size: 1.0 KB (1036 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:428772feb6e62b97d52b2d9c94afc9fbb2907c5d2255918c6a6a21585f22faf2`  
		Last Modified: Mon, 30 Nov 2026 20:12:13 GMT  
		Size: 1.0 KB (1006 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:34294053862d0d3d840e27603070f4ab631a277b648d0ce9271ab75f08f19003`  
		Last Modified: Mon, 30 Nov 2026 20:12:13 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e0900d94b2b65c3214a92f156137b3448343fcb10b6f29452d4ba7445611461b`  
		Last Modified: Mon, 30 Nov 2026 20:12:11 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1ff664278a9d7e82cdc44b9eeeb3bab61913d9d75bb3e7bb0ee5ae22e4b3b5c5`  
		Last Modified: Mon, 30 Nov 2026 20:12:12 GMT  
		Size: 70.0 KB (70010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1396f035a3fe096bef52d09db00d3755e914e45d6828f6e085e34d97a4f7ef70`  
		Last Modified: Mon, 30 Nov 2026 20:12:11 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:08357665cbd16357e0a77b1bb4620d286221eea96649c1d4686bb1b2feb49223`  
		Last Modified: Mon, 30 Nov 2026 20:12:16 GMT  
		Size: 43.7 MB (43747828 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f0bbe67eaeddeeb9f95632d3d2067f36185e9bb0ba7c392d7ff6f8eff0b4658d`  
		Last Modified: Mon, 30 Nov 2026 20:12:11 GMT  
		Size: 81.2 KB (81158 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:11-jre-nanoserver` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:9458496ccd15374c95613fc45c4ed9774bbf15f95b714c91c754cd2dff4a5ff3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.2 MB (170197061 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:835ccf7e40504014a2c9cf76adf12be8dae8227a8700f3ead2cf50033d7bfd02`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Mon, 30 Nov 2026 20:12:02 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:12:02 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 20:12:02 GMT
ENV JAVA_HOME=C:\openjdk-11
# Mon, 30 Nov 2026 20:12:03 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:12:09 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:12:09 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:24 GMT
COPY dir:dc2eee05edce7996ea06c71c885c9c89788f33ff00796b939be3aae815c5118a in C:\openjdk-11 
# Mon, 30 Nov 2026 20:12:28 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:533f90db12914056d2c2d338afdeb6ce815e38f2a5fdf28be8b9614e39964ffc`  
		Last Modified: Fri, 13 Nov 2026 18:24:32 GMT  
		Size: 126.3 MB (126273899 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:634cbfa57af9002660a3bda16b2e95d7c61a76b474f728bf38ab50cde08df73c`  
		Last Modified: Mon, 30 Nov 2026 20:12:33 GMT  
		Size: 1.1 KB (1087 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:333220fd8f54cc786adba0e34e62d401dc9509156b8ab94af1d386d11b5355b4`  
		Last Modified: Mon, 30 Nov 2026 20:12:33 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:363dac1241f7933aab6a3844d700497584e864f6d9b8d0b9ed7982770a83c21d`  
		Last Modified: Mon, 30 Nov 2026 20:12:33 GMT  
		Size: 1.1 KB (1078 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:060af63f17fd7d25d8cf9667fb368d9dc91638bad950d5b95c45ecfe10db1992`  
		Last Modified: Mon, 30 Nov 2026 20:12:31 GMT  
		Size: 1.1 KB (1062 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b878d207e8e09725180ec24b6d7e4be12270daf73c66c75aae4eb4e38398d73f`  
		Last Modified: Mon, 30 Nov 2026 20:12:31 GMT  
		Size: 80.9 KB (80877 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d4da659ed24b3b924e6cde6ab756321ca94a1e3b4ed77c16c0d45928f307fdc`  
		Last Modified: Mon, 30 Nov 2026 20:12:31 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:381044b427ca651ffeeb5539cfcd14216806a426c842d43f417761b9872c2f0e`  
		Last Modified: Mon, 30 Nov 2026 20:12:36 GMT  
		Size: 43.7 MB (43747733 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bcddc0095a3d2691227521bf69909fd89b6305ac74a0512e29f742862971ab66`  
		Last Modified: Mon, 30 Nov 2026 20:12:31 GMT  
		Size: 89.2 KB (89181 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
