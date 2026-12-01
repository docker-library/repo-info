## `eclipse-temurin:27-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:7133ba215eab1b4cc36b82c2ba875cf94d17442d74fd27c395ece57e33feb955
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `eclipse-temurin:27-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull eclipse-temurin@sha256:824a9192bedc7f44cf9699c5416d6083d7cac3f1f84cc13817a885bca209a505
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.2 MB (340180006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42e8f85800f301e0ffa6736f492822322ed754005bc2cbe6d631d3b2fdbbff06`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 11 Nov 2026 22:43:48 GMT
RUN Apply image 10.0.26100.33828
# Mon, 30 Nov 2026 20:11:54 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:11:54 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 30 Nov 2026 20:11:55 GMT
ENV JAVA_HOME=C:\openjdk-27
# Mon, 30 Nov 2026 20:11:56 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:12:00 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:12:00 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:17 GMT
COPY dir:ecb32b2ebe47c43ddc1d30eb99277ed5b2ecc40f33f418ad6260a072976c4945 in C:\openjdk-27 
# Mon, 30 Nov 2026 20:12:22 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Mon, 30 Nov 2026 20:12:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6ba6a8d6630dc641648821a651879fd111e21b736d72f09f1eabafe7a0e18a9a`  
		Last Modified: Fri, 13 Nov 2026 21:31:52 GMT  
		Size: 200.2 MB (200239817 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4a552dd7710955dab697dc3cc25096aa7248ca32e256b9f60580ad2fcbe1d1da`  
		Last Modified: Mon, 30 Nov 2026 20:12:29 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:de1bb06bacc2068881c3d3985893aeb3947adf7bb69535e3db82d3394814ffd1`  
		Last Modified: Mon, 30 Nov 2026 20:12:29 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b0f06f4806dbe7ff389f18604a71dd0f5fcaa262f1b5a13cf82ec70893802fc4`  
		Last Modified: Mon, 30 Nov 2026 20:12:28 GMT  
		Size: 1.1 KB (1072 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a6312029fcfc6433d76de1f073e0750243109b978aea3ffa327e6e89b2b290f6`  
		Last Modified: Mon, 30 Nov 2026 20:12:28 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:48c259b391908838dc687e8f788126aaa3e289d326eae72a678578489d7fedbe`  
		Last Modified: Mon, 30 Nov 2026 20:12:27 GMT  
		Size: 71.6 KB (71565 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:87792c4bd309ddce9d010d131079da41a25e2f4ad6f77b52057cded00ea9ff1b`  
		Last Modified: Mon, 30 Nov 2026 20:12:27 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1aee79ea330c5d1063b36f8006f033c056f011e21691a3b62c5df23b7b7bb965`  
		Last Modified: Mon, 30 Nov 2026 20:12:38 GMT  
		Size: 139.8 MB (139750326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ef100c8a7511bb58aa20e2234004ff982b9c9fe627232618c39a917baed5eb5e`  
		Last Modified: Mon, 30 Nov 2026 20:12:27 GMT  
		Size: 112.1 KB (112090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e3b38a371aebb05b8d2e7c56ca9c41bf8881ca56d965ea4fc6c29126b2e5b038`  
		Last Modified: Mon, 30 Nov 2026 20:12:27 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
