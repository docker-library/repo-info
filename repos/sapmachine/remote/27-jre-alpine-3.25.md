## `sapmachine:27-jre-alpine-3.25`

```console
$ docker pull sapmachine@sha256:07f785c4f370cc5e8fd56034a9697f0f7e65154cd2631620b9544a4f9271f454
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:27-jre-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:8f74319ffd72058aa8f3fea73d7084be9e40dbcf9232702d16af3ed9d6b3f413
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.7 MB (64749527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d2efc5096ab5ba2b8f166a1fb866001f3a0a856608de3e4bcf6f719e9fc34f4`
-	Default Command: `["sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:23:07 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-27-jre=27.0.1.1-r0 # buildkit
# Tue, 08 Dec 2026 22:23:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-sapmachine-jre
# Tue, 08 Dec 2026 22:23:07 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d01c1c4be2a3ec9f6a6abc2066516727311d8947430b710c19e3c54c1b0d0682`  
		Last Modified: Tue, 08 Dec 2026 22:23:19 GMT  
		Size: 60.9 MB (60879443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:7b23500b0e8601e19138c15f5ed97990e2e482fd4e83b655366a06e895e3a4e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **438.3 KB (438256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b75daeb90dd330177b7c4c6e81fc092b1e8b47067bfc155f21199a53c7cbe0c`

```dockerfile
```

-	Layers:
	-	`sha256:f045fccecc089af4130dafda63ee1e95b500be122bb145d28a9dd555b8702b5c`  
		Last Modified: Tue, 08 Dec 2026 22:23:17 GMT  
		Size: 431.0 KB (430966 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a3a3a0548b150fc249c8a67798f9438a73308701f91c8f2069e36273edf8c2e`  
		Last Modified: Tue, 08 Dec 2026 22:23:17 GMT  
		Size: 7.3 KB (7290 bytes)  
		MIME: application/vnd.in-toto+json
