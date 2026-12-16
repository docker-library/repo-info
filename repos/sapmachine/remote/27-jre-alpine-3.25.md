## `sapmachine:27-jre-alpine-3.25`

```console
$ docker pull sapmachine@sha256:90e3ddff6455d83bc0313eb82f16d87895144d066200de937bd8f3bdb455d742
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:27-jre-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:adae822cc1b3d2d5477df9f29e53fc4b10b779519d8c4f2214323814c1d44c7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.8 MB (64753347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:607dc5d9d8d7c666711c8edc3a63cb45c1fc69c84a995a4901b98539c44d0cf2`
-	Default Command: `["sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:58:46 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-27-jre=27.0.1.1-r0 # buildkit
# Wed, 16 Dec 2026 02:58:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-sapmachine-jre
# Wed, 16 Dec 2026 02:58:46 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:756579361ffecdf83165490bfc3ef7cbb48432429ccf33e72e4e5af10cf93a51`  
		Last Modified: Wed, 16 Dec 2026 02:59:26 GMT  
		Size: 60.9 MB (60879530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:7714a69f9b14731bc87bc493428bdb8c86c4bc8ab9a1dd88f403b699f94a83d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **454.2 KB (454196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f934e215fca083cf0b71c222bef268a8c997a345bf537cd2e46dd56cf142cf5`

```dockerfile
```

-	Layers:
	-	`sha256:a8bbfe32870f17229a0488dbcde86aee37d6925df8d1b0bbf85f4d59fe532280`  
		Last Modified: Wed, 16 Dec 2026 02:59:24 GMT  
		Size: 446.9 KB (446905 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86c1bf3004ae675b4cdd8b34577b7f9a9ea4581c72ee92d549d703c6a5178392`  
		Last Modified: Wed, 16 Dec 2026 02:59:24 GMT  
		Size: 7.3 KB (7291 bytes)  
		MIME: application/vnd.in-toto+json
