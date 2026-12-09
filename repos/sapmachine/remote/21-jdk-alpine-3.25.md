## `sapmachine:21-jdk-alpine-3.25`

```console
$ docker pull sapmachine@sha256:e8478dfc918de4d4dedc06cedd859b925c97c96e0fcabcb3e232bb397ea3631e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:21-jdk-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:02f631b5727ff01165766eb8ad5df06cdad150f4c3763095ce91cda4f2378d16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.4 MB (224351613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31763b618fefad5e18fbf98d630fcd1733a9b44580ba1ff7be4ca5e6e98d7b46`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:25:07 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-21-jdk=21.0.13.1-r0 # buildkit
# Tue, 08 Dec 2026 22:25:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-sapmachine-jdk
# Tue, 08 Dec 2026 22:25:07 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ae317b5d6a7c4b13f4818ec208e558ca3964d761986a4ae6955169f696d0c74`  
		Last Modified: Tue, 08 Dec 2026 22:25:28 GMT  
		Size: 220.5 MB (220481529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:c78ed09b07aec62126da94a26ccee96bc56c56eccff6ae40d220acc366385def
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **521.0 KB (520995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b00f7f5ef9cb87adbd7048d96321d562c6d3eaf2ac3948bb45554eb3fbf004f8`

```dockerfile
```

-	Layers:
	-	`sha256:240b36a598c1acf859892ef7213874fd7b3b6a12862643315a36a55b105cff4b`  
		Last Modified: Tue, 08 Dec 2026 22:25:24 GMT  
		Size: 513.4 KB (513362 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:108febd5426e5265598fa4daeadd56587bf849e14f2d3175347c0403eb9c3638`  
		Last Modified: Tue, 08 Dec 2026 22:25:24 GMT  
		Size: 7.6 KB (7633 bytes)  
		MIME: application/vnd.in-toto+json
