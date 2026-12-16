## `sapmachine:21-jre-alpine-3.25`

```console
$ docker pull sapmachine@sha256:d744248801b3e887f26ddef964a558600689e1700574248054f973d72ebc4ba7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:21-jre-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:6dd80106f58f9448dcce0eb268fc5490e3842e481bff5aab7fcdf9031ce48b6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.3 MB (67285361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c24c7db776376ffb991a799a4e2e634df4792c0fcb1ab388bd16d2a4e1ee985`
-	Default Command: `["sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:01:26 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-21-jre=21.0.13.1-r0 # buildkit
# Wed, 16 Dec 2026 03:01:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-sapmachine-jre
# Wed, 16 Dec 2026 03:01:26 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f82aa42d152551280507cfa26a32abbd22a34f52b6f20c4dfeee6aa3f9d7d296`  
		Last Modified: Wed, 16 Dec 2026 03:02:05 GMT  
		Size: 63.4 MB (63411544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:71cc0812297209ac5e6681281b933c318c0d297b9bee05e2e2321fc685048f40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **450.9 KB (450916 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2aefd4d0afb54a1139619971a3db5ddb0541cecf6881e4672dd70124e2c8fd0`

```dockerfile
```

-	Layers:
	-	`sha256:34c91a8477e4fea05bc9195d4c22221d4ba5409afb3c38bce3497d8be9ba401c`  
		Last Modified: Wed, 16 Dec 2026 03:02:04 GMT  
		Size: 443.9 KB (443946 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6111a03f89d3fb63e9e63ab953d243a1999a0cf7af884cc5ac583ead49050a7f`  
		Last Modified: Wed, 16 Dec 2026 03:02:04 GMT  
		Size: 7.0 KB (6970 bytes)  
		MIME: application/vnd.in-toto+json
