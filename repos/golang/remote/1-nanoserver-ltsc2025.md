## `golang:1-nanoserver-ltsc2025`

```console
$ docker pull golang@sha256:70fbd67866e72dcdf953e5c43ac7b0d22821f58553423760fb56eaa5473df3e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `golang:1-nanoserver-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull golang@sha256:63a1fde544c0c1d5aca8d452a591d0c7674ddaa8decc2090da99d689078c499d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273676936 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ede19055a99400bda811d8a294a24e45c1347ce720c917cb75b1296f8c9e698`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Wed, 11 Nov 2026 22:43:48 GMT
RUN Apply image 10.0.26100.33828
# Tue, 08 Dec 2026 18:40:26 GMT
SHELL [cmd /S /C]
# Tue, 08 Dec 2026 18:40:27 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 18:40:28 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 18:40:38 GMT
RUN setx /m PATH "%GOPATH%\bin;C:\Program Files\Go\bin;%PATH%"
# Tue, 08 Dec 2026 18:40:39 GMT
USER ContainerUser
# Tue, 08 Dec 2026 18:40:40 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:42:29 GMT
COPY dir:d9ca626ddea26682b11fc506c6ff56233446969eb1ecfee8f3b15e10f46dfe5f in C:\Program Files\Go 
# Tue, 08 Dec 2026 18:42:31 GMT
RUN go version
# Tue, 08 Dec 2026 18:42:32 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:6ba6a8d6630dc641648821a651879fd111e21b736d72f09f1eabafe7a0e18a9a`  
		Last Modified: Fri, 13 Nov 2026 21:31:52 GMT  
		Size: 200.2 MB (200239817 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:050657453658159c108012b154150a851c30b66ef2af633e6be6048a4f2d6caa`  
		Last Modified: Tue, 08 Dec 2026 18:42:38 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14c351c1fb6b1d4ed95232b680e02c94e28798de60500f5422b71f855a579464`  
		Last Modified: Tue, 08 Dec 2026 18:42:38 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:52c28fb7662c7c89d4b3fc372b930b280aa7003590aa48b9870c32d5fa1037a2`  
		Last Modified: Tue, 08 Dec 2026 18:42:38 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bbcd0c6761bb2c2bced183d04858dbc9421b6fa5fab73f6194cf6a51a38757c7`  
		Last Modified: Tue, 08 Dec 2026 18:42:38 GMT  
		Size: 72.5 KB (72497 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ae22d8ddefa37a051df17b2cd7a070dce62f0068e1ea6d4509872772eeea9523`  
		Last Modified: Tue, 08 Dec 2026 18:42:36 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cba9e396019b14a3e05ce215589597a37d038a266269dfd693d042c1f2313453`  
		Last Modified: Tue, 08 Dec 2026 18:42:36 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1951cfc14173914dba37b9c4f00d6e89f79361ec3f7c4f637daa9aa829e3ef69`  
		Last Modified: Tue, 08 Dec 2026 18:42:47 GMT  
		Size: 73.3 MB (73279301 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:06d48065c18174091185b9e731e38e7ca3d618062ea5e1533325a22811f40d25`  
		Last Modified: Tue, 08 Dec 2026 18:42:36 GMT  
		Size: 78.9 KB (78917 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f01906ec15d632bb458b9b27f140c7d462e3bc7d33bce6eddae9074dadadb184`  
		Last Modified: Tue, 08 Dec 2026 18:42:36 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
