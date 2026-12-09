## `mongo:8-nanoserver-ltsc2022`

```console
$ docker pull mongo@sha256:a645ebd7cfd64d0db6e82e629726eaf9c2fe12ecf4372a1264129676006a1a45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `mongo:8-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull mongo@sha256:9811cf94654629f698198578ec4635ebf417cb6a552952f4bdcf5abc881e343c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1050681028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a94c65870b6751486e01bd99e5e0bfcd8be31f604b8fe911d48f3364e3c6a0a`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 23:17:23 GMT
SHELL [cmd /S /C]
# Tue, 08 Dec 2026 23:17:24 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:17:25 GMT
RUN setx /m PATH "C:\mongodb\bin;%PATH%"
# Tue, 08 Dec 2026 23:17:26 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:17:27 GMT
COPY multi:edf1670f741f0c0f034ec218dc51015484becee19afd9d4d712d1a864fd379ff in C:\Windows\System32\ 
# Tue, 08 Dec 2026 23:17:27 GMT
ENV MONGO_VERSION=8.3.18
# Tue, 08 Dec 2026 23:18:12 GMT
COPY dir:08d9cbe6baeb1a2287ffbaa2305dec461a70794da4e6239fc802cf6ab2ba9677 in C:\mongodb 
# Tue, 08 Dec 2026 23:18:39 GMT
RUN mongod --version
# Tue, 08 Dec 2026 23:18:40 GMT
VOLUME [C:\data\db C:\data\configdb]
# Tue, 08 Dec 2026 23:18:40 GMT
EXPOSE 27017
# Tue, 08 Dec 2026 23:18:41 GMT
CMD ["mongod" "--bind_ip_all"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eebfdd2e7012eaa28e47912d640d7fc25514c868e208eae4b9af9c91d836397d`  
		Last Modified: Tue, 08 Dec 2026 23:18:56 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c6ff783ba71894327040b8052c8ccbb40f72a44be63f67a2a9d6ebdfb857b684`  
		Last Modified: Tue, 08 Dec 2026 23:18:55 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d316a1b1696994dc555eb3b73ac591cad125af2effcec49292a6e7481565f8a8`  
		Last Modified: Tue, 08 Dec 2026 23:18:54 GMT  
		Size: 76.8 KB (76825 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1c1cf0d1a712d5876fb616f888e447dfbac9448320d1c9ad504ff0e8e9ba6746`  
		Last Modified: Tue, 08 Dec 2026 23:18:54 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5291be1bb74ad3026a83c7eaec3c28231ee962efc9cf473d299369fec6fa6abb`  
		Last Modified: Tue, 08 Dec 2026 23:18:54 GMT  
		Size: 300.4 KB (300387 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fa5761f6199d2fea28d213e5692cdf664c4be06459998897347021b0ec6fbe3f`  
		Last Modified: Tue, 08 Dec 2026 23:18:54 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c81e9f826ac1fb6bd61dfabe94767010303cd450cee0fd684b8e262c0662a488`  
		Last Modified: Tue, 08 Dec 2026 23:20:01 GMT  
		Size: 923.6 MB (923553781 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c6a86472a092fb58212ab66adca069046e53b6e826b240a7822b159a7e871d89`  
		Last Modified: Tue, 08 Dec 2026 23:18:52 GMT  
		Size: 86.3 KB (86256 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e5356865da800306db6868530610d55e253fb63ee376f00d7b070ce0cba6c093`  
		Last Modified: Tue, 08 Dec 2026 23:18:52 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0359f0a5930778acd3f2ca448c8704e3fe0f234ac1cc9b910a62fdc9aaa402e1`  
		Last Modified: Tue, 08 Dec 2026 23:18:52 GMT  
		Size: 1.1 KB (1072 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:017af305d9f6619365b1b877a70ae2c9de9e299ee662a906f73cf2280c6cabc4`  
		Last Modified: Tue, 08 Dec 2026 23:18:52 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
