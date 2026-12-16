## `sapmachine:27-jdk-alpine-3.25`

```console
$ docker pull sapmachine@sha256:46df8fd3272028e0af9bbf58b9dc4e7365134c7be2709b4d140205ddfc1b2351
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:27-jdk-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:802d696551f3494acceb8a2e41e0fd2f6773b795f67224962b76bc49b86e94db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.6 MB (143573885 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fd1bc8408f6cb689139b96598c7109bb7b6920602ac9477ac73c2c544cdb16a`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:58:59 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-27-jdk=27.0.1.1-r0 # buildkit
# Wed, 16 Dec 2026 02:58:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-sapmachine-jdk
# Wed, 16 Dec 2026 02:58:59 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4138b4eb46e8bc7ce1e64250fe5c776abe3d6daf515967e8c5920bfd1e83eebf`  
		Last Modified: Wed, 16 Dec 2026 02:59:45 GMT  
		Size: 139.7 MB (139700068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:3da555f2f6e421d56a78d9398af64e9e5df2c1f8df49017ef4782e2bdccc9956
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **478.4 KB (478444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc1e4b8486705579a0bb27d1cfb412a6af855bf73c8e294f597876a4524739c6`

```dockerfile
```

-	Layers:
	-	`sha256:e9a7e067b4b6e2428ff0c0ac37c7c0feb5798a183c177699b81ffffb02e5d619`  
		Last Modified: Wed, 16 Dec 2026 02:59:42 GMT  
		Size: 470.2 KB (470176 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:440ac9b18902648b66cb005cdd4b403ac6516bde637c1c56c7b07c8034461841`  
		Last Modified: Wed, 16 Dec 2026 02:59:42 GMT  
		Size: 8.3 KB (8268 bytes)  
		MIME: application/vnd.in-toto+json
