## `eclipse-temurin:8u514-b01-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:25e32c6696f35e8e52376546d84442ed83d8463a68ff2c0ca9f26dcb526b4283
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:8u514-b01-jre-nanoserver` - windows version 10.0.26100.33828; amd64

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

### `eclipse-temurin:8u514-b01-jre-nanoserver` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:b41722d9ae44c63e7d9efeebb704129013dc9b67b52cd5e73cbdb14e0fe4b87e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.5 MB (166491569 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c781d631926e58fc6b23c3c1729b2457176e0e38c67f8da26ea32952ba64b11`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Mon, 30 Nov 2026 20:11:53 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:11:53 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 20:11:54 GMT
ENV JAVA_HOME=C:\openjdk-8
# Mon, 30 Nov 2026 20:11:55 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:12:08 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:12:09 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:31 GMT
COPY dir:96cc649d09d07492aeea9fff73c7de3bda12eb86fdba1c2490cec483cac5db23 in C:\openjdk-8 
# Mon, 30 Nov 2026 20:12:37 GMT
RUN echo Verifying install ...     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:533f90db12914056d2c2d338afdeb6ce815e38f2a5fdf28be8b9614e39964ffc`  
		Last Modified: Fri, 13 Nov 2026 18:24:32 GMT  
		Size: 126.3 MB (126273899 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b12ccbad35173d802958657d7bacab5142eb71e2c980ad3856749b4cc1f5562b`  
		Last Modified: Mon, 30 Nov 2026 20:12:43 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1e63aec51522d01e4bbea0b21e04f09da22c3874cd3a6d55c4743c37229e18b2`  
		Last Modified: Mon, 30 Nov 2026 20:12:43 GMT  
		Size: 1.1 KB (1080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c30304fc37dc70808019673c1806ad160c0478053885b7a633175dcbb8f26eee`  
		Last Modified: Mon, 30 Nov 2026 20:12:43 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:408990d754eaea80f210fa22face9013a1399dd86c70da43652425b1dedd512b`  
		Last Modified: Mon, 30 Nov 2026 20:12:41 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:61b3774da318be4dbe7db7ae09a30a99e130024c4badaa907119e4defdc5ea95`  
		Last Modified: Mon, 30 Nov 2026 20:12:41 GMT  
		Size: 80.7 KB (80746 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:174d5cc0d922f9768d45b3e98f41fcf6841e38cb59c027ad8bbd5d6b4c98bc6c`  
		Last Modified: Mon, 30 Nov 2026 20:12:42 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4a37e2505d87a8b86bb48810f3039f8388acc1ddf8f0e74b104f93c2dc59e0a6`  
		Last Modified: Mon, 30 Nov 2026 20:12:45 GMT  
		Size: 40.0 MB (40024646 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b0664c977f08a64fb31ade3172bd011df322f33d9f25c1f0e40c042690aea0e`  
		Last Modified: Mon, 30 Nov 2026 20:12:41 GMT  
		Size: 106.9 KB (106942 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
