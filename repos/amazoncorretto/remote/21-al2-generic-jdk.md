## `amazoncorretto:21-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:eff9257335eaf49a0f89ec0ebe7dc92c1f7ed21d5af2785d82df4a4a39ea383f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:29fc5235db51f94d38b2bf2e4c4b460f1efc3dcccb1adfd872a5d7100a29d32b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228851692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7b7021b4d81875cd6d956af2ca64cbf3b9986f05097dc7dae1de0a6d883b857`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:18 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:18 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Thu, 17 Dec 2026 22:12:18 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:18 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03f5c6e7799c83e60b65d0a140d146b8f4f6ca068194fc24af09da5157da8c53`  
		Last Modified: Thu, 17 Dec 2026 22:13:00 GMT  
		Size: 165.9 MB (165916578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0f53f4018367d008af2794ef761b96bf9e5f26e7ffd1e568e3be7e9b7a66a805
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5582504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:147de6d445fbbadad08ef8f51fa66512baa3d7f5e3309175d6d8717304facad4`

```dockerfile
```

-	Layers:
	-	`sha256:8b2be18c8682489c97f803fa99310e7c86887a7d5b1843d520ece1df727272ec`  
		Last Modified: Thu, 17 Dec 2026 22:12:57 GMT  
		Size: 5.6 MB (5571594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d80e36c80091ce88c7196590be43337befb12f407f5e812058e3531f3e63ba1`  
		Last Modified: Thu, 17 Dec 2026 22:12:56 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:6b6e8ef13a34867afba553d73089ccfb25ed5239296673f27534575173771509
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228924023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f561839132d229612f0b06cb36b5708cab9be5469585a79c73f2c0387b00919`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:06 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:06 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Thu, 17 Dec 2026 22:12:06 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d31ea5dd18720479b9ce53934328f08d60ff40f2bb953c0386c513c18c70e`  
		Last Modified: Thu, 17 Dec 2026 22:13:02 GMT  
		Size: 164.1 MB (164129439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:14eeaeeb6309e58591962406f0afe08e3061c0a0c8ceb41f7e27fa2f658b0e54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5581321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89993c2cb22d695a38299a359163e2d19b8a183a936411c5566d5fb56fa1d827`

```dockerfile
```

-	Layers:
	-	`sha256:eb40c257fcf856ca31cd2032941c96f849574f8dc05f5ca918ea96b3af809cc2`  
		Last Modified: Thu, 17 Dec 2026 22:12:59 GMT  
		Size: 5.6 MB (5570271 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:126e563cf37919d10d45eaff263b2df130a2630b09fe9e64f48c3c86243fd4cf`  
		Last Modified: Thu, 17 Dec 2026 22:12:59 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
