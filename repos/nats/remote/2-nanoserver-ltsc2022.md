## `nats:2-nanoserver-ltsc2022`

```console
$ docker pull nats@sha256:fadde8137e4603882d87d799afd93be60803b35d17d22d22ca9264fb7907d1c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `nats:2-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull nats@sha256:59c749b7664ebcd2c3b61496c41f1351d1c4a1788e1f002d23ef2561c3c5a470
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.3 MB (134275618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d40a540000bae488d9d614decfe5de66883becb3e7920d56c6bbd275201c7415`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:49:51 GMT
RUN cmd /S /C #(nop)  ENV NATS_DOCKERIZED=1
# Tue, 08 Dec 2026 22:49:52 GMT
RUN cmd /S /C #(nop) COPY file:c5ba8ddabfa6bdb884d582c2eb77790c07981a344bb31247325541a7a60e20d4 in C:\nats-server.exe 
# Tue, 08 Dec 2026 22:49:52 GMT
RUN cmd /S /C #(nop) COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 08 Dec 2026 22:49:53 GMT
RUN cmd /S /C #(nop)  EXPOSE 4222 6222 8222
# Tue, 08 Dec 2026 22:49:53 GMT
RUN cmd /S /C #(nop)  ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 08 Dec 2026 22:49:54 GMT
RUN cmd /S /C #(nop)  CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b6cea9dcb7ef6fe99c69c4bbfd95ad508c3929f6b7d0aa958d12246d6c349545`  
		Last Modified: Tue, 08 Dec 2026 22:49:59 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5cba2f5e554ce53093fa4d739b2d434894ac0e524b8650390afc0ae96c733b8`  
		Last Modified: Tue, 08 Dec 2026 22:49:59 GMT  
		Size: 7.6 MB (7613324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e448a27a702de512513f59ead65b974583a5179072237403fdff22e494fb7988`  
		Last Modified: Tue, 08 Dec 2026 22:49:58 GMT  
		Size: 1.7 KB (1673 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:750c4f559b3c0d85869148b5f8e7c27b8f27300d567d0fd1520b8e77ad26dff4`  
		Last Modified: Tue, 08 Dec 2026 22:49:58 GMT  
		Size: 1.1 KB (1065 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0e3e74a741caec89f302cc86989c0790654b1b7d82b23d44ca0dce9df856f34d`  
		Last Modified: Tue, 08 Dec 2026 22:49:58 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b9079a911c451fc8837099cc5de2e349afeb50e74d9caf100e1d870bab897b08`  
		Last Modified: Tue, 08 Dec 2026 22:49:58 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
