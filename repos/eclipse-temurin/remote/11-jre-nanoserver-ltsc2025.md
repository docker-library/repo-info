## `eclipse-temurin:11-jre-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:88361b334be21f7d89f6855e84dfe2d07638a590d29b8f26026a91390fede2ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `eclipse-temurin:11-jre-nanoserver-ltsc2025` - windows version 10.0.26100.33828; amd64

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
