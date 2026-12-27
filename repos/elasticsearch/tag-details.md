<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `elasticsearch`

-	[`elasticsearch:8.19.27`](#elasticsearch81927)
-	[`elasticsearch:9.5.9`](#elasticsearch959)
-	[`elasticsearch:9.6.0`](#elasticsearch960)

## `elasticsearch:8.19.27`

```console
$ docker pull elasticsearch@sha256:eb37f58646a901dc7727cf448cae36daaefaba79de33b5058dab79aa4c04aefb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 0

## `elasticsearch:9.5.9`

```console
$ docker pull elasticsearch@sha256:eb37f58646a901dc7727cf448cae36daaefaba79de33b5058dab79aa4c04aefb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 0

## `elasticsearch:9.6.0`

```console
$ docker pull elasticsearch@sha256:48b1ab981c4d6b5589eece05dcb26269fd4957105adcfadfca07a2c54b3f5b68
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.6.0` - linux; amd64

```console
$ docker pull elasticsearch@sha256:08204de32ab12016393439e7196d51ceaa059608b204c0333b710a3c532cd5a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **766.0 MB (766013703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d44095db2cc0d0cc56bb3403505bbba83ec13b123d51950ae59e9794bd791af`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Fri, 18 Dec 2026 21:29:12 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:29:12 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 18 Dec 2026 21:30:35 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:30:35 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:30:35 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 18 Dec 2026 21:30:45 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:30:45 GMT
ENV SHELL=/bin/bash
# Fri, 18 Dec 2026 21:30:45 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 18 Dec 2026 21:30:45 GMT
LABEL org.label-schema.build-date=2026-12-01T21:35:14.664057884Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T21:35:14.664057884Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Fri, 18 Dec 2026 21:30:45 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 18 Dec 2026 21:30:45 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:30:45 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:30:45 GMT
CMD ["eswrapper"]
# Fri, 18 Dec 2026 21:30:45 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f51657466b46ae6d4e807927a2ec33c84298256d496b77d157863445599ec16a`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 4.4 MB (4387624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b645cc26b0617d9bf09430d8d79ca2748aba6cfa1dd5d1069ce33f883de6b99b`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 1.5 KB (1531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4097acd553cdaa6edd3f11c7dffe13e0171520ce949f353fd0cd086414f7c2f2`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 9.5 KB (9533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39cd1d0d451bf01533f7a083ce8ebd3efe920d766cf326cb9b73cffacbf860c6`  
		Last Modified: Fri, 18 Dec 2026 21:32:28 GMT  
		Size: 720.9 MB (720906840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb948f30c7ae2961c8891d02a22c35d97b10e29ee06d3d124e4ac29b02e00e5c`  
		Last Modified: Fri, 18 Dec 2026 21:32:16 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d6bac8da92fece7e859c008e9330697dd2688589090c3928148347309916052`  
		Last Modified: Fri, 18 Dec 2026 21:32:16 GMT  
		Size: 1.7 KB (1721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2cee3e1783b90e3dcd32be6c0066d0d72550c29ce61cdb3d0c92051ebbdcd43`  
		Last Modified: Fri, 18 Dec 2026 21:32:17 GMT  
		Size: 75.2 KB (75172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdbe7a288a123dfa6f999d08c54eed429b7412125f1af46fb918ae69cade52d3`  
		Last Modified: Fri, 18 Dec 2026 21:32:18 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.6.0` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:35e9593bf1aff6c39c1ae57465b137f3f9d348338026d44eadf782df71d2d22c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2820921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6a774b37a5f6abff90df4c58cb2a23ff5eff86189491d948e82d3927330c0e4`

```dockerfile
```

-	Layers:
	-	`sha256:ecc97744352cfdd62640f111c401c932283ce9c1145144647b8aa8f09d7b0153`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 2.8 MB (2786013 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f658ca0c512b47561b6c4e2213ba1792eb6d31b793f61ff431cccde778c207a1`  
		Last Modified: Fri, 18 Dec 2026 21:32:15 GMT  
		Size: 34.9 KB (34908 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.6.0` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:8fb99f13ef38cc3410278b5d132df859ade96f84481fab83a4ff40bbc23b0cfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **609.6 MB (609558615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67f89ff9f81ef40cc2a90190204146ffe03717d60da715d3bf338cf43adb5ace`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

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
# Fri, 18 Dec 2026 21:28:11 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:28:11 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 18 Dec 2026 21:29:30 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 18 Dec 2026 21:29:30 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 18 Dec 2026 21:29:30 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 18 Dec 2026 21:29:37 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:29:37 GMT
ENV SHELL=/bin/bash
# Fri, 18 Dec 2026 21:29:37 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:29:38 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 18 Dec 2026 21:29:38 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 18 Dec 2026 21:29:38 GMT
LABEL org.label-schema.build-date=2026-12-01T21:35:14.664057884Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T21:35:14.664057884Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Fri, 18 Dec 2026 21:29:38 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 18 Dec 2026 21:29:38 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 18 Dec 2026 21:29:38 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:29:38 GMT
CMD ["eswrapper"]
# Fri, 18 Dec 2026 21:29:38 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab9dd305452f50ea6236f210fe3587ac8d163b1382258ce818e4c43b2551c3bc`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 4.4 MB (4383270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fbfd0d8d2d6dfffb0cce9980d46ad0b80e381ce3450740c01756d5bb0be6d8b`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 1.5 KB (1528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc4a0e7161a149ea35452178c32cb5972b8aae0edb24b0b10196c23898be4c35`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 9.1 KB (9103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9060f2befcc331d49edf529e3bbf3117b4f4d2a4309f4ecab95243aaa13c82c`  
		Last Modified: Fri, 18 Dec 2026 21:31:07 GMT  
		Size: 566.3 MB (566337054 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1587e0e65f4877d50010d91e610bc65e8eebeb406f81427727fd3e82cc897b0`  
		Last Modified: Fri, 18 Dec 2026 21:30:58 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2b4b44c60151b98b9e67d37456bc89e843403bb84b8adf234748e4783a7ecae`  
		Last Modified: Fri, 18 Dec 2026 21:30:58 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:591aedfa275db2e9b5e2b7874f35eeef957ffeff6316dbae8f3eb12cfc4db4e5`  
		Last Modified: Fri, 18 Dec 2026 21:30:59 GMT  
		Size: 74.1 KB (74106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:640c4275f237a9128785b274f7b4d404e21c4f530e48f1ba87f4b0417c4b76d1`  
		Last Modified: Fri, 18 Dec 2026 21:30:59 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.6.0` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:97d5efe67502b0ea105979680437db2839343aefe123efbdd05655b4f2caa33d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2819883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37507d211d3daba725cd5b3533366a2b897fe744dc26285a24505a2adc0d83fe`

```dockerfile
```

-	Layers:
	-	`sha256:0732c131b9b86cf1c4e14be33321ae4deca5aa8187be21ea009b170a723cdd43`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 2.8 MB (2784793 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95970bb0d6ef4e9851ba9148c0faf9b7e40c34f9022db407928e00600cdc2458`  
		Last Modified: Fri, 18 Dec 2026 21:30:57 GMT  
		Size: 35.1 KB (35090 bytes)  
		MIME: application/vnd.in-toto+json
