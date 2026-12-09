## `sapmachine:21-jre-alpine-3.25`

```console
$ docker pull sapmachine@sha256:95b73b8516072519267f5904822e8a588565f0f4db9e1bafe9e6b24fc2c2e94f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:21-jre-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:924e5986d9fff95705d3d9460c430d34a81c9e08a43fe3c8cf3ae4d9e704e775
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.3 MB (67281596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e45d2ec8079a6a60f07e3691b7ec04c517e4e037c09f9d12c29bf245dac5342`
-	Default Command: `["sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:24:49 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-21-jre=21.0.13.1-r0 # buildkit
# Tue, 08 Dec 2026 22:24:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-sapmachine-jre
# Tue, 08 Dec 2026 22:24:49 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90c54ad9a795e13d6bd8b7fe318bb3283c338f6b0e7e0b1667f828a1babc031c`  
		Last Modified: Tue, 08 Dec 2026 22:25:02 GMT  
		Size: 63.4 MB (63411512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:d4bdc7eeab9bce71dca05681c3f0dc808b158b26922f59b782ba097348899848
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **435.0 KB (434977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5b0ab9d0b3c139ccb24361ac33938962593ef832314ec1b757134541357b461`

```dockerfile
```

-	Layers:
	-	`sha256:429b99a2ab95755db30500567f2c4c6325dcb3730ec6cd1dc4048afd8c734320`  
		Last Modified: Tue, 08 Dec 2026 22:25:00 GMT  
		Size: 428.0 KB (428007 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:acdb84238d4e45e42623834cfcc170108b32c571b00d9f6dfd3241fccd93870f`  
		Last Modified: Tue, 08 Dec 2026 22:25:00 GMT  
		Size: 7.0 KB (6970 bytes)  
		MIME: application/vnd.in-toto+json
