## `eclipse-temurin:25-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:df03a7b6aacfa0e11907699ebe3f1d4a4752a52171cb335261ac57356945832f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:25-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:d18f669cb2b9cbdebfd03bc232e2c26d9d81579ad1c55b885162ad2442aae7e3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **265.0 MB (265030859 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22c3b38b2d31df59a0ebcae924274454287eb496c3c4d031649f8ad1de07a66f`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:53:20 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:55 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 08 Dec 2026 23:14:55 GMT
ENV JAVA_HOME=C:\openjdk-25
# Tue, 08 Dec 2026 23:14:56 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:57 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:58 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:44 GMT
COPY dir:49028415edc5a0751f2cddd13f228d889916ebf69085ab65d7b60cd3dfcd8476 in C:\openjdk-25 
# Tue, 08 Dec 2026 23:15:48 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 23:15:48 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9806f631d4a30451e9b2fcca45af26a18fce7e1d8fd4a9655600c5044293f33c`  
		Last Modified: Tue, 08 Dec 2026 22:54:27 GMT  
		Size: 1.1 KB (1090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3256642db650a9ec2ee8064c0ca41ca9b6204c32030ec61d439a6e681de9a219`  
		Last Modified: Tue, 08 Dec 2026 23:15:54 GMT  
		Size: 1.1 KB (1080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c41a386a9417bd430a9e5a5c2ef6f276499cf01f1193f7df6079b08d48ba7e25`  
		Last Modified: Tue, 08 Dec 2026 23:15:54 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:75f339550ccd7b6e5bdaad4da73b2cf2774fd7d63f8b509abb22433a2a5fe288`  
		Last Modified: Tue, 08 Dec 2026 23:15:54 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df4c4b471c639327d1f036b267043661317a7aaedd9feb5e950d56b37e08e1bd`  
		Last Modified: Tue, 08 Dec 2026 23:15:52 GMT  
		Size: 77.2 KB (77240 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:93393db12ec35f125e4573de4db96347a987cec5af7e0121a19f92170062771c`  
		Last Modified: Tue, 08 Dec 2026 23:15:52 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:323b62bf6a6b357ec7bbf205e85dedd04f9527a4c8b29e9d43ab168f8d3922a7`  
		Last Modified: Tue, 08 Dec 2026 23:16:03 GMT  
		Size: 138.2 MB (138182187 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7a433899a823e37be2f85d5c411b78a7b7c5602b5380077b6a4963a26557d84e`  
		Last Modified: Tue, 08 Dec 2026 23:15:52 GMT  
		Size: 108.7 KB (108672 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8012b694d6e8234fa82a48a9227718e5e995bd057c3a81d4db2a41fa307244a5`  
		Last Modified: Tue, 08 Dec 2026 23:15:52 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
