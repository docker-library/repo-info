<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `kibana`

-	[`kibana:8.19.27`](#kibana81927)
-	[`kibana:9.5.9`](#kibana959)
-	[`kibana:9.6.0`](#kibana960)

## `kibana:8.19.27`

**does not exist** (yet?)

## `kibana:9.5.9`

**does not exist** (yet?)

## `kibana:9.6.0`

```console
$ docker pull kibana@sha256:e243c8ad2445310f1c369671a72545550a73461d36f1b32d37bb7b812c656104
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.6.0` - linux; amd64

```console
$ docker pull kibana@sha256:a990b6fe9f50f0ca4771e3e4964750990d8beb2c4dc0d6fa18d55fc77d2c9554
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **556.3 MB (556321450 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e451bebc37a7cec8394bcba23c96bf4c8ca2cf3383ada869fb0db73320af9fd1`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:29:38 GMT
ENV container oci
# Thu, 17 Dec 2026 08:29:39 GMT
COPY dir:57fc1d144984b8b54218bc8ba1b9669482a2a80ed89df3e0a983771dd11124e5 in /      
# Thu, 17 Dec 2026 08:29:39 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:29:39 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /root/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:28:39Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:28:39Z" "architecture"="x86_64" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:28:39Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Fri, 18 Dec 2026 21:29:47 GMT
EXPOSE map[5601/tcp:{}]
# Fri, 18 Dec 2026 21:29:47 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:38:19 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 18 Dec 2026 21:38:19 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
RUN fc-cache -v # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
WORKDIR /usr/share/kibana
# Fri, 18 Dec 2026 21:38:20 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:38:20 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:38:20 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 18 Dec 2026 21:38:20 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:38:21 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 18 Dec 2026 21:38:21 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 18 Dec 2026 21:38:21 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 18 Dec 2026 21:38:21 GMT
LABEL org.label-schema.build-date=2026-12-01T17:33:44.534Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=7cd2c77d4e30b20bab895da66b523614d1df4931 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T17:33:44.534Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=7cd2c77d4e30b20bab895da66b523614d1df4931 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Fri, 18 Dec 2026 21:38:21 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 18 Dec 2026 21:38:22 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:38:22 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 18 Dec 2026 21:38:22 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 18 Dec 2026 21:38:22 GMT
USER 1000
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cbf74f90cceed30a84786960dcbd14ea9cb270e497ca55a9874653c26241219`  
		Last Modified: Fri, 18 Dec 2026 21:40:15 GMT  
		Size: 19.3 MB (19326047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aa84711409e3d21317e1210596683d6cbbc1262f08d90d30adffcbf68730526`  
		Last Modified: Fri, 18 Dec 2026 21:40:24 GMT  
		Size: 479.8 MB (479807504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a75f6446202a8e479bad5ce0509237fe56a991e027b744ebda26ca5b9abc9bbf`  
		Last Modified: Fri, 18 Dec 2026 21:40:14 GMT  
		Size: 9.5 KB (9531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85c68a78153443571e204b0d00d79e805d93432e7aee7eb5f6812fa45fcc899d`  
		Last Modified: Fri, 18 Dec 2026 21:40:15 GMT  
		Size: 16.5 MB (16460488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e55d91a37b2d5bcbe5ce315ef1929cd2c633d73b7e80aa8eb695a88b5259563a`  
		Last Modified: Fri, 18 Dec 2026 21:40:15 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08e0784f46de32f4df724144a4e03cc81f2d5898921d247dd68b6dbb6995e932`  
		Last Modified: Fri, 18 Dec 2026 21:40:17 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cad7e830f6206042b2394baf2c90142bab83058d22bb4accc344012f927d1150`  
		Last Modified: Fri, 18 Dec 2026 21:40:16 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60fe4ee5b7e771a9973129f5708284472db4c6e210ff66905dabd6b87cffd690`  
		Last Modified: Fri, 18 Dec 2026 21:40:17 GMT  
		Size: 5.1 KB (5136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19b0f19b36baca7d54bee8066dab777f18c26997f2225b39eca95794769d9ec3`  
		Last Modified: Fri, 18 Dec 2026 21:40:18 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24663a37181bb15eea9f0861c6e857b667344c8fcfff236ac0001e6e9ab65387`  
		Last Modified: Fri, 18 Dec 2026 21:40:18 GMT  
		Size: 74.5 KB (74523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c22b4625ca43e8b9e8f19994f2fd41d160fcdae0c19a44f7cb270c962ebcb9`  
		Last Modified: Fri, 18 Dec 2026 21:40:18 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00bdefe0adcf9032af45ed0ec62d5073d722ec89a9d7718d31304c4049d8aea`  
		Last Modified: Fri, 18 Dec 2026 21:40:19 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.6.0` - unknown; unknown

```console
$ docker pull kibana@sha256:08f09b91c436e2e55435401753e5afc0b763ff359c3b0d5f5797d67e0f07f6cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6169096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40297e58f5096c74402daea26fb7825e9b77916fdf0ef158ee92fe2357933e90`

```dockerfile
```

-	Layers:
	-	`sha256:5f1707b9a2e3eacc66f20a3cd73f75ce9afb2d4d7b291c27d18d08e01851a4bc`  
		Last Modified: Fri, 18 Dec 2026 21:40:15 GMT  
		Size: 6.1 MB (6125870 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c155c9234fc83a51c8e3966233c4ec30933aca066729ad626a8ed7220ff30ef2`  
		Last Modified: Fri, 18 Dec 2026 21:40:14 GMT  
		Size: 43.2 KB (43226 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.6.0` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:ab8a0c81291c56c419ccbfc592b8bde8f73fe35391cb911a6967869b575e73e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **567.1 MB (567062663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4dae9223509155e54db1f3e993f24ab70335863978b8064139a5206681803c1d`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:30:47 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:30:48 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:30:48 GMT
ENV container oci
# Thu, 17 Dec 2026 08:30:49 GMT
COPY dir:100fcda4b6f33b01166054a872615cbe6ec230ef8e99418d9362016e067eb639 in /      
# Thu, 17 Dec 2026 08:30:49 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:30:49 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:30:50 GMT
COPY dir:24248e9db5f508d12e0aa87bab1c74af11e534c46b4461c2b1cbf4e0b7313ed7 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:30:50 GMT
COPY dir:24248e9db5f508d12e0aa87bab1c74af11e534c46b4461c2b1cbf4e0b7313ed7 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:30:50 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:30:15Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:30:15Z" "architecture"="aarch64" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:30:15Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Fri, 18 Dec 2026 21:28:46 GMT
EXPOSE map[5601/tcp:{}]
# Fri, 18 Dec 2026 21:28:46 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:35:47 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
RUN fc-cache -v # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
WORKDIR /usr/share/kibana
# Fri, 18 Dec 2026 21:35:48 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:35:48 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:35:48 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Fri, 18 Dec 2026 21:35:48 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:35:49 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Fri, 18 Dec 2026 21:35:50 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Fri, 18 Dec 2026 21:35:50 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Fri, 18 Dec 2026 21:35:50 GMT
LABEL org.label-schema.build-date=2026-12-01T17:33:44.534Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=7cd2c77d4e30b20bab895da66b523614d1df4931 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T17:33:44.534Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=7cd2c77d4e30b20bab895da66b523614d1df4931 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Fri, 18 Dec 2026 21:35:50 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Fri, 18 Dec 2026 21:35:50 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:35:50 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Fri, 18 Dec 2026 21:35:50 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Fri, 18 Dec 2026 21:35:50 GMT
USER 1000
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c45ce5cae9a2ea77ed35836cce71f7fcf405dcfddfd8df5768fedf7e0480a163`  
		Last Modified: Fri, 18 Dec 2026 21:37:56 GMT  
		Size: 19.3 MB (19268122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b951af4a091b1d1f2cfe73c37d57e5046afa54572f5ac76cbcab07c1ddec32e8`  
		Last Modified: Fri, 18 Dec 2026 21:38:04 GMT  
		Size: 492.5 MB (492487590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47fff70a9d3f16953a984ddc8c7dcdfcff5404e879556a407ddad2410135f6d1`  
		Last Modified: Fri, 18 Dec 2026 21:37:55 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2e00a1657bd616914f9b62864085f729825c10ba20d7d5efca02a8a9817b562`  
		Last Modified: Fri, 18 Dec 2026 21:37:56 GMT  
		Size: 16.5 MB (16460487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b651523293ab1df905e2c4534508bdf3067e9b9f74d67533aaf5561228c06005`  
		Last Modified: Fri, 18 Dec 2026 21:37:56 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9a62159fe5593320eb90365fca240d9867b6748aa3ece9e902e00450d55e04`  
		Last Modified: Fri, 18 Dec 2026 21:37:57 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba918100e30dd9d42fb9f2ce34bb9ce779c524493085ace314ac0cd6eeeb3d0`  
		Last Modified: Fri, 18 Dec 2026 21:37:57 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ce5cd49caa44fb9dd8d8f009fdd1352f147a35af527d193e6f7731e8bfb4a2`  
		Last Modified: Fri, 18 Dec 2026 21:37:57 GMT  
		Size: 5.1 KB (5136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:312735752e79299efaafe440a455e2caec19d8ca6c174d7c29b7b797397173ff`  
		Last Modified: Fri, 18 Dec 2026 21:37:58 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69dd825f112a734c53110ca57a924a544995eb89ec455cc76131aa399e2d6804`  
		Last Modified: Fri, 18 Dec 2026 21:37:58 GMT  
		Size: 73.5 KB (73450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4228d2df35f304dc2a015cf7431f0edecbd6fb2c9d0170a9a7bdaf4149d88c1`  
		Last Modified: Fri, 18 Dec 2026 21:37:59 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10d324d68fd9d6bdb8e50a62f205f3c67ef1d6960817d2cc9601d2e28464ec39`  
		Last Modified: Fri, 18 Dec 2026 21:37:59 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.6.0` - unknown; unknown

```console
$ docker pull kibana@sha256:a2a5cca3fa1a764363762824ad97890446d3203d341bdbdab7e1f4c7b62c9127
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6165331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b516d2f6f711ba51f9863ca3d31c822af17521d0275bd92e5b8d2b9ebea1237`

```dockerfile
```

-	Layers:
	-	`sha256:3e299f8d82161b953a7e90bcaa33b8bd831720f024eec14bff576e68563ab53b`  
		Last Modified: Fri, 18 Dec 2026 21:37:55 GMT  
		Size: 6.1 MB (6121848 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c618c6a8db2cdc2ff0a37f50923d467265bb8564a4e9941c12981718156908e1`  
		Last Modified: Fri, 18 Dec 2026 21:37:54 GMT  
		Size: 43.5 KB (43483 bytes)  
		MIME: application/vnd.in-toto+json
