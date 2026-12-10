## `amazoncorretto:8u514-al2-generic`

```console
$ docker pull amazoncorretto@sha256:8b74c3059917ca30824687314d55a1c1632e6b55fe3a55e960d939c0a8834838
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-generic` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:98267f52046616bf1ebfad43b4de42a6ef4d3ff3196e25049e03e255466a5d8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (122994876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9da9fc182aeed18938cfe513bc829eb70b1e22ebaf4e7779cd4663d57a2ee4e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:05 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:05 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 09 Dec 2026 22:09:05 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:218ad8fef857be0f3aaf478a422934bb8e76e38c8d4bc24c546abdba14b258d5`  
		Last Modified: Wed, 09 Dec 2026 22:09:18 GMT  
		Size: 60.1 MB (60056322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-generic` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5523666bc5fd57c3525bfc5887872249dafa6554ec19d15d421d1498cf59256d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5366685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5ff46ab7572de27504152f73250c9fbe209204915a956d8ac771f4da9ca26e3`

```dockerfile
```

-	Layers:
	-	`sha256:dc991f56ee36f6c7e693d92b4c1a83ff6b258df2dfb346e2af1e235b1e5ad0e4`  
		Last Modified: Wed, 09 Dec 2026 22:09:17 GMT  
		Size: 5.4 MB (5355776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a7d27cfd3a816abea45115a4ce30b8d9e84ead4b179252053654b562ddb3fe8e`  
		Last Modified: Wed, 09 Dec 2026 22:09:17 GMT  
		Size: 10.9 KB (10909 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-generic` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3534131190a5e9600e9dc475caa78e673d11f533a0a5798b7a770552da8f2c83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.7 MB (124705196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de5c523b7b4ca7a3cf3afaebf4a8ffad47a2d5ca8f394d6c759a4e4bc97c2ab4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:08:46 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:08:46 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 09 Dec 2026 22:08:46 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:08:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d9a94906963a51f49d1a14668d692622e6635c4204cd7d20e6fd3f9828b202b`  
		Last Modified: Wed, 09 Dec 2026 22:09:01 GMT  
		Size: 59.9 MB (59917716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-generic` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:05338de60e116cee97fb21fd8767b981dc1db2a786f13a8d6e162c9e26c6b4b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5366387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8391f71a4a555ec95df074f1d9134f2d21e90a6983c92a0f10359cbfea4bbd6`

```dockerfile
```

-	Layers:
	-	`sha256:dfaee736e4626308ba85db5706ccc6e5a4b8c75ed7e034cbeb885b45eabfc90a`  
		Last Modified: Wed, 09 Dec 2026 22:08:59 GMT  
		Size: 5.4 MB (5355338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62d0f8e809ca89302d455bc84e6f7b24dd623937ee9a2bdbf8e4f4912f646c31`  
		Last Modified: Wed, 09 Dec 2026 22:08:59 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
