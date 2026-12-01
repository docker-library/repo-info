## `eclipse-temurin:27-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:f0693542019cd6dada9ed49c2e5d8a881b1e2ea154abd48689e7cb573caf1c2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:27-jdk-nanoserver` - windows version 10.0.26100.33828; amd64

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

### `eclipse-temurin:27-jdk-nanoserver` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:8d9e9f31b0a5a77d6afdafd8882da676a75bed6dab536075e9d82f4e50bb5219
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **266.2 MB (266215566 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc6040787fe0b5b99aa2240fa4ffdfcea69737312d1158f75d42ddf9bc371a32`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Mon, 30 Nov 2026 20:11:54 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:14:11 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 30 Nov 2026 20:14:11 GMT
ENV JAVA_HOME=C:\openjdk-27
# Mon, 30 Nov 2026 20:14:12 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:14:13 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:14:14 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:14:44 GMT
COPY dir:ecb32b2ebe47c43ddc1d30eb99277ed5b2ecc40f33f418ad6260a072976c4945 in C:\openjdk-27 
# Mon, 30 Nov 2026 20:14:48 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Mon, 30 Nov 2026 20:14:50 GMT
CMD ["jshell"]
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
	-	`sha256:eed335253ffb3e5bbfd907ab097d2807f00c2f637ce878729a90dc91f9b6882b`  
		Last Modified: Mon, 30 Nov 2026 20:14:55 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:973a51ccf1b1224845210c4a3a1664a300abb8981c307d0d7300d280a5ab9468`  
		Last Modified: Mon, 30 Nov 2026 20:14:55 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:39f61dd7b86418782a4c60278c000827defb1141e6beccdc16ae96024a87e1a9`  
		Last Modified: Mon, 30 Nov 2026 20:14:55 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7cd0fba988252ce2a1e9106c4bd3abf5890e09da995a5c223cd22e2709cf3309`  
		Last Modified: Mon, 30 Nov 2026 20:14:54 GMT  
		Size: 76.7 KB (76744 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f5706432b81f1476e3485ab76edce8c4d1ec7ab5faafd8faccc349c378f5629`  
		Last Modified: Mon, 30 Nov 2026 20:14:54 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f8513c6d2baf2c00ecaf8025c6d26fc1a99fd0049167bfa081dac7a8fc6a49b4`  
		Last Modified: Mon, 30 Nov 2026 20:15:05 GMT  
		Size: 139.8 MB (139750014 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5b38462e5cab03054ec1b22b5251cf571f8a5875f802be416f879251a87ac335`  
		Last Modified: Mon, 30 Nov 2026 20:14:54 GMT  
		Size: 108.6 KB (108553 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d4131270aba2e50eb56eb414f757ec62705b19ee34763a480dee6241d1ec049c`  
		Last Modified: Mon, 30 Nov 2026 20:14:54 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
