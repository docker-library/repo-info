## `eclipse-temurin:11-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:398a59bcc053d2b771bfd7574a58969d03f17450ba43139d2044b667a9056a93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:11-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.5873; amd64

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
