## `sapmachine:21-jdk-alpine-3.25`

```console
$ docker pull sapmachine@sha256:95a7ac651c41d29db7043b0085180c0156cec256117b3c6c1d08d65269ee7f68
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:21-jdk-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:3372c7e68c76eb66e3c36d0c4bd9e22fa9a23306e8fa2eab6401e2e1b00084f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.4 MB (224355526 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:274d6c97ba6c2d63779667fb0c36289eff551f6601ad756d409e2f4868d33012`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:01:33 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-21-jdk=21.0.13.1-r0 # buildkit
# Wed, 16 Dec 2026 03:01:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-sapmachine-jdk
# Wed, 16 Dec 2026 03:01:33 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4f76fd1ce04ed9809915558bcadcf9009d4f11b15f73ae29d2852eb60b4c8c7`  
		Last Modified: Wed, 16 Dec 2026 03:02:26 GMT  
		Size: 220.5 MB (220481709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:e0a97f7f044a33d07c467ce70a1d59b650844eed37c95b8283b41fbc6ccc3ad2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **536.9 KB (536934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:614cad738bd82db6362593be50219dcdc84fce68ffe7a6ee2df4ce2a0636f86c`

```dockerfile
```

-	Layers:
	-	`sha256:25eba20ac80e122d4410f85c87b1a0459fe88356df4b3820afaae68e5d12bee0`  
		Last Modified: Wed, 16 Dec 2026 03:02:21 GMT  
		Size: 529.3 KB (529301 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43c80a6334c25402381c4747af2fb19e586c7da6781840f75fb216924c969101`  
		Last Modified: Wed, 16 Dec 2026 03:02:21 GMT  
		Size: 7.6 KB (7633 bytes)  
		MIME: application/vnd.in-toto+json
