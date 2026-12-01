## `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:a425e5181443d18097c548c5122ea2d494c2a61efb896cfefee4ccf0eb1f96eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2022` - windows version 10.0.20348.5873; amd64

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
