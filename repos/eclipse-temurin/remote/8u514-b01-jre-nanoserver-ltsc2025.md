## `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:aa1f4377bf690ec79e2c44a7d35b7b04f9b090f5cc55477536c5bcfc4772f9ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull eclipse-temurin@sha256:17250f6ae0165971ac39a7a03fd429bed276f4d1d991db4755cb6932c64ae795
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.4 MB (240423490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34bc38540d943509ba3cfe98cf12380e2b70b79c4c8077dfc4fde0afc408b09b`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 11 Nov 2026 22:43:48 GMT
RUN Apply image 10.0.26100.33828
# Mon, 30 Nov 2026 20:11:39 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:11:39 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 20:11:40 GMT
ENV JAVA_HOME=C:\openjdk-8
# Mon, 30 Nov 2026 20:11:40 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:11:52 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:11:53 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:05 GMT
COPY dir:96cc649d09d07492aeea9fff73c7de3bda12eb86fdba1c2490cec483cac5db23 in C:\openjdk-8 
# Mon, 30 Nov 2026 20:12:10 GMT
RUN echo Verifying install ...     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:6ba6a8d6630dc641648821a651879fd111e21b736d72f09f1eabafe7a0e18a9a`  
		Last Modified: Fri, 13 Nov 2026 21:31:52 GMT  
		Size: 200.2 MB (200239817 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e8e0ab66663c94ee0e5962a42c73093dccd41509ad54e838064c0f04ffc53a84`  
		Last Modified: Mon, 30 Nov 2026 20:12:16 GMT  
		Size: 1.1 KB (1054 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c22dcbe494d30646cef242894cc047a644a1b1b1f356d99b71c51e3cbfff30ee`  
		Last Modified: Mon, 30 Nov 2026 20:12:16 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e7eb559e4846232733d0063575f8db828b5028c3ed8358c44438778cfd6dc18f`  
		Last Modified: Mon, 30 Nov 2026 20:12:16 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6a7f8fb35c18449179890a624a42fce2091337404a5810e3cefe1cfbba25b154`  
		Last Modified: Mon, 30 Nov 2026 20:12:14 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7d6a451fb25bd7b68b9ba412ed671da52cd640ad3e9207da0282fc90cee8e0ca`  
		Last Modified: Mon, 30 Nov 2026 20:12:14 GMT  
		Size: 70.4 KB (70376 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7a3aa08e2f057c5c5c5723241def1d6de3e230c8dd969160b48a9d02c91c85ad`  
		Last Modified: Mon, 30 Nov 2026 20:12:14 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9a7239286b3f47f9531c98990b73b517de0a4775bd84258cef69598129cc8eff`  
		Last Modified: Mon, 30 Nov 2026 20:12:18 GMT  
		Size: 40.0 MB (40024508 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4944b938806c8d499139d7d6faf1a225a99d87a4c1581ec3355779fd70ab43cb`  
		Last Modified: Mon, 30 Nov 2026 20:12:14 GMT  
		Size: 83.6 KB (83636 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
