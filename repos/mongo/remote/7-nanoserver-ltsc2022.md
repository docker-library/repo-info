## `mongo:7-nanoserver-ltsc2022`

```console
$ docker pull mongo@sha256:fb74c7b015de67ed9a3ec534d051b9d125e6e4d1ba11a51d6c5efb21f4900d10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `mongo:7-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull mongo@sha256:855b8a5f96a5e52cb447820ce5d4dd5b01533c9183eff1f7790ae74efb02de87
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **754.8 MB (754801628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4d9f7b35748055d5ea08d939904b5156336d62c72f3fdcff1fbf5138df02aaa`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:34:26 GMT
SHELL [cmd /S /C]
# Fri, 11 Dec 2026 01:34:26 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:34:28 GMT
RUN setx /m PATH "C:\mongodb\bin;%PATH%"
# Fri, 11 Dec 2026 01:34:29 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:34:30 GMT
COPY multi:540d6dd70b1e7484f1958dc08b337aeb56cf8a92fe38be4c279dd406990d6935 in C:\Windows\System32\ 
# Fri, 11 Dec 2026 01:34:32 GMT
ENV MONGO_VERSION=7.0.50
# Fri, 11 Dec 2026 01:35:01 GMT
COPY dir:a55d7e62c04cfac110c3aa761502913cbbe64761f176197f4cc7303dde360386 in C:\mongodb 
# Fri, 11 Dec 2026 01:35:19 GMT
RUN mongod --version
# Fri, 11 Dec 2026 01:35:19 GMT
VOLUME [C:\data\db C:\data\configdb]
# Fri, 11 Dec 2026 01:35:20 GMT
EXPOSE 27017
# Fri, 11 Dec 2026 01:35:20 GMT
CMD ["mongod" "--bind_ip_all"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ea09f437f7e11d5b32c64c84b73109ee60368b1351184a96f8c4e1d2d35d8c24`  
		Last Modified: Fri, 11 Dec 2026 01:35:27 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:67f90ec94d71392beef56bc4d9f1ea335d044b3effe3e907045d9595630303d3`  
		Last Modified: Fri, 11 Dec 2026 01:35:27 GMT  
		Size: 1.1 KB (1084 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c910e5bfe837ca7ffb9603546c59f95a8c78fa6d3bc90902cd8932ffa7e25b95`  
		Last Modified: Fri, 11 Dec 2026 01:35:26 GMT  
		Size: 77.5 KB (77481 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c109bd8f18c52f325731e18ad9a3e4a603d90304a18f2ed00dc2aa3a185559a6`  
		Last Modified: Fri, 11 Dec 2026 01:35:26 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eddee06c38f399cc50e66f161035793c1761dd5b1e44d78fcf0055c8540b8516`  
		Last Modified: Fri, 11 Dec 2026 01:35:26 GMT  
		Size: 275.2 KB (275171 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5394209723d6379f37a238d267a954d54b6ec156ac97cd31efaaf973f618a71c`  
		Last Modified: Fri, 11 Dec 2026 01:35:26 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:484e2aaf1f11166a1f79eeaca7ed7e77fe0c859447cb9a36c4c4e388cea28cee`  
		Last Modified: Fri, 11 Dec 2026 01:36:13 GMT  
		Size: 627.7 MB (627700101 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fbdc0f7cec4c9b6a3f1099e73ad937bdf47fc4d1054322d8892967a0e8ab7b19`  
		Last Modified: Fri, 11 Dec 2026 01:35:24 GMT  
		Size: 86.4 KB (86427 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5e4b5b8c7745cd37fa7824324a91b6e549a6e4ebe0347c8810e4a2a6428719de`  
		Last Modified: Fri, 11 Dec 2026 01:35:24 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:60cd0d9675df81a559e6bb686d52cf38e332d6dd576924e08b1a40fe68bc97d6`  
		Last Modified: Fri, 11 Dec 2026 01:35:24 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f122f3be22370a6c823457b6f39d7d53f0393d15789abfb988ebdcadb9b2477`  
		Last Modified: Fri, 11 Dec 2026 01:35:24 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
