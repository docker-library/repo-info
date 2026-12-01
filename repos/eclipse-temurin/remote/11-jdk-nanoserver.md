## `eclipse-temurin:11-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:f8eac4cf0fe7bfc4f462e8baf5919bd23e8c53a37fc908a4b59db3a8fc741ca1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:11-jdk-nanoserver` - windows version 10.0.26100.33828; amd64

```console
$ docker pull eclipse-temurin@sha256:b1e0bfc7447c419e7c004ae9781fc56796644eebded21da9b24f22ed91893d48
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **395.3 MB (395286590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea775d2bf0bc75ff87cc61d7f299ca611a38736cac0ffdef1340bfc732ddeee8`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 11 Nov 2026 22:43:48 GMT
RUN Apply image 10.0.26100.33828
# Mon, 30 Nov 2026 20:11:53 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:11:54 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 20:11:55 GMT
ENV JAVA_HOME=C:\openjdk-11
# Mon, 30 Nov 2026 20:11:55 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:12:00 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:12:01 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:26 GMT
COPY dir:0f344c0ddaa3ee6a52b6f0f30e9f3998555d54202a43bc9e392f1f6c87f0262e in C:\openjdk-11 
# Mon, 30 Nov 2026 20:12:31 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Mon, 30 Nov 2026 20:12:32 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6ba6a8d6630dc641648821a651879fd111e21b736d72f09f1eabafe7a0e18a9a`  
		Last Modified: Fri, 13 Nov 2026 21:31:52 GMT  
		Size: 200.2 MB (200239817 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fbb6ea8648746db6b202b10f46fb2fe7ca377a5991c936f251d6fc73dd1ab0fe`  
		Last Modified: Mon, 30 Nov 2026 20:12:38 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6cc5b69a8fd8626239613f04c1a31d17496a7b1e00ba11f2b36353863ded4522`  
		Last Modified: Mon, 30 Nov 2026 20:12:38 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b8fcdea1f42f0c5cfcfa0cc1b12e6b7dcd35a9d60bfbfd50f2c7cd39cff124d3`  
		Last Modified: Mon, 30 Nov 2026 20:12:38 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2e90939ebdb8087f40ee5a9d0fb49938f4542e2015d13199b557d6031bd34ff2`  
		Last Modified: Mon, 30 Nov 2026 20:12:38 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8bbe743f84d2e0888b902c1bd8d882772fac639ca63b37e96db3dd785d9aa326`  
		Last Modified: Mon, 30 Nov 2026 20:12:36 GMT  
		Size: 71.7 KB (71732 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:90ddceaa5e0e8f12b28cede96c013949593c620461c24067336d8b25d286e429`  
		Last Modified: Mon, 30 Nov 2026 20:12:36 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e323b29fb8df1cc20f5818d0a381d8c68fbad0c58afbbe3358bcb8f59ed025b9`  
		Last Modified: Mon, 30 Nov 2026 20:12:47 GMT  
		Size: 194.9 MB (194856581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1c859e455294e9b927f774a3110b65ec72928ba3c5e3f16d54bbcff989b61106`  
		Last Modified: Mon, 30 Nov 2026 20:12:37 GMT  
		Size: 112.3 KB (112306 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b1ea06a5af7f95516dd5c38764497339c1b580245c3e873489f101b94e0f939f`  
		Last Modified: Mon, 30 Nov 2026 20:12:36 GMT  
		Size: 1.0 KB (1007 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:11-jdk-nanoserver` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:47271e4f4299a152b98d0453d7381a25bc120cff6ec36a49d06361ac44a8be06
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **321.3 MB (321317304 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf1bdd6c170ff5a163e61861f3a7d4164cc418b8bb54976849413dd20454392d`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Mon, 30 Nov 2026 20:12:00 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:12:01 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 20:12:01 GMT
ENV JAVA_HOME=C:\openjdk-11
# Mon, 30 Nov 2026 20:12:01 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:12:08 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:12:08 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:58 GMT
COPY dir:0f344c0ddaa3ee6a52b6f0f30e9f3998555d54202a43bc9e392f1f6c87f0262e in C:\openjdk-11 
# Mon, 30 Nov 2026 20:13:04 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Mon, 30 Nov 2026 20:13:05 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:533f90db12914056d2c2d338afdeb6ce815e38f2a5fdf28be8b9614e39964ffc`  
		Last Modified: Fri, 13 Nov 2026 18:24:32 GMT  
		Size: 126.3 MB (126273899 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:75a8a8fdcb06c2b3e03443a15c7456c0992d6962ce4a27c3f3e30c29ad08b867`  
		Last Modified: Mon, 30 Nov 2026 20:13:10 GMT  
		Size: 1.1 KB (1093 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fb09315a3e347dce81f789ee707f3e8b5fe52546bce46a42db630caa95c7259f`  
		Last Modified: Mon, 30 Nov 2026 20:13:10 GMT  
		Size: 1.1 KB (1072 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:88617ce2bcf3269bee72641feebd64365f99752c53b5a45a943a6ceff65e2caa`  
		Last Modified: Mon, 30 Nov 2026 20:13:10 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:18a698701b3edde6661ba311e217b965ab407022d6ad51e6984271d76e0396ad`  
		Last Modified: Mon, 30 Nov 2026 20:13:10 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cf104d1716be24939ceea47a220589f042889c02d0cfe17ebe213e10faabd671`  
		Last Modified: Mon, 30 Nov 2026 20:13:09 GMT  
		Size: 72.2 KB (72158 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3a7986dfbced8d7205801d9a436bd3ba80577a3f3007d86d17d8b79c63401cb2`  
		Last Modified: Mon, 30 Nov 2026 20:13:09 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bd20ab1d397e9ea2bc1d4c207afb294f250d6aa6fd87743ec392d2e6eedf726e`  
		Last Modified: Mon, 30 Nov 2026 20:13:19 GMT  
		Size: 194.9 MB (194856538 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5f5d524ec55e38a5b31b9d0022f4c1dc62c96f841c4d3662cb69bedf5fd02ce3`  
		Last Modified: Mon, 30 Nov 2026 20:13:09 GMT  
		Size: 108.4 KB (108361 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a8732b59d62064405746c51d67a2c63c86df05be74034731c19dbcd433d742a`  
		Last Modified: Mon, 30 Nov 2026 20:13:09 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
