<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `elasticsearch`

-	[`elasticsearch:8.19.26`](#elasticsearch81926)
-	[`elasticsearch:9.4.10`](#elasticsearch9410)
-	[`elasticsearch:9.5.7`](#elasticsearch957)

## `elasticsearch:8.19.26`

```console
$ docker pull elasticsearch@sha256:e17c4d0d7220e9097af41c881f49d9fc649af226d8495f0e1083b8dd1bbda2d3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:8.19.26` - linux; amd64

```console
$ docker pull elasticsearch@sha256:484c369ef592f1a658229bf6e246d73b594450399585e7a9bff527c3512dfe5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **720.7 MB (720704344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67aac05fa2e74ae7ea38d22cfd4f7af2a09bfd37959e1e6eebf3f4a57a7a5c92`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:10:29 GMT
RUN ln -sf bash /bin/sh && for iter in 1 2 3 4 5 6 7 8 9 10; do       export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get upgrade -y &&       apt-get install -y --no-install-recommends         ca-certificates curl netcat-openbsd p11-kit unzip zip  &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* &&       exit_code=0 && break ||         exit_code=$? && echo "apt-get error: retry $iter in 10s" && sleep 10;     done;     exit $exit_code # buildkit
# Wed, 02 Dec 2026 05:10:29 GMT
RUN userdel -r ubuntu &&     groupadd -g 1000 elasticsearch &&     useradd --uid 1000 --gid 1000 --home-dir /usr/share/elasticsearch --create-home --shell /bin/bash elasticsearch &&     usermod -aG root elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Wed, 02 Dec 2026 05:10:29 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 05:10:29 GMT
WORKDIR /usr/share/elasticsearch
# Wed, 02 Dec 2026 05:11:20 GMT
COPY --chown=0:0 /usr/share/elasticsearch /usr/share/elasticsearch # buildkit
# Wed, 02 Dec 2026 05:11:20 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 05:11:20 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:11:20 GMT
ENV SHELL=/bin/bash
# Wed, 02 Dec 2026 05:11:20 GMT
COPY bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:11:20 GMT
RUN chmod g=u /etc/passwd &&     chmod 0555 /usr/local/bin/docker-entrypoint.sh &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Wed, 02 Dec 2026 05:11:20 GMT
COPY bin/docker-openjdk /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Wed, 02 Dec 2026 05:11:21 GMT
RUN /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Wed, 02 Dec 2026 05:11:21 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Wed, 02 Dec 2026 05:11:21 GMT
LABEL org.label-schema.build-date=2026-11-19T05:07:06.704032607Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=c4a373185f14fffc55d2c04c3def6368addab03b org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T05:07:06.704032607Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=c4a373185f14fffc55d2c04c3def6368addab03b org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 02 Dec 2026 05:11:21 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:11:21 GMT
CMD ["eswrapper"]
# Wed, 02 Dec 2026 05:11:21 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cb3c13fc0f1fd6ae2d8f368dda867422cb8900ffe40c447675fd29e113ae7fb`  
		Last Modified: Wed, 02 Dec 2026 05:12:14 GMT  
		Size: 6.9 MB (6853802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a8e553d303c82d0b6ab03862682060970183cb315ade74c023cebbc8b5c3875`  
		Last Modified: Wed, 02 Dec 2026 05:12:14 GMT  
		Size: 3.5 KB (3529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412ac19d8893524a12800524499afa7725e1ee2045ff0d7fc97ce61b93616e86`  
		Last Modified: Wed, 02 Dec 2026 05:12:26 GMT  
		Size: 683.8 MB (683788086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e62333e0222e7a0d7d07bf5edc5c5f4de57f208bae44c068c3aa94393a3beb97`  
		Last Modified: Wed, 02 Dec 2026 05:12:14 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7906bf03f88399af2ba2d3eba43239f3a5eff38932b588b6bd7215862b442825`  
		Last Modified: Wed, 02 Dec 2026 05:12:15 GMT  
		Size: 1.7 KB (1718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0311dcd9d70729d9a769f1a58eee4ae85e5b982a88f1cb5b6d7e4cf9963c474`  
		Last Modified: Wed, 02 Dec 2026 05:12:15 GMT  
		Size: 164.2 KB (164188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e53baf6ba351241845b86feba88ae3482353e6076139563002d7e5953bd5f90f`  
		Last Modified: Wed, 02 Dec 2026 05:12:16 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1740b76ed237b4cd5625c7e50c21cdb95c05bdb629764b8a1116acf2c149a379`  
		Last Modified: Wed, 02 Dec 2026 05:12:16 GMT  
		Size: 89.2 KB (89234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:8.19.26` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:6e57f0b0a7c21d1e6e5933e454eb0aa2e44035cca811e08c1b2896b7c055e7e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3218077 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4596a0bee74678e9346ed6920232aa2790f4b4817e9481ca5e41a9e8ff1e2e`

```dockerfile
```

-	Layers:
	-	`sha256:a5223f459ffe1623f33671a4dc108346964c2ca6a0ac40ec5aaf7828aeb5c066`  
		Last Modified: Wed, 02 Dec 2026 05:12:14 GMT  
		Size: 3.2 MB (3181262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4ba22ecdc9700b473f334140c1efa1b59a208d626893092bae588cd44486a4f`  
		Last Modified: Wed, 02 Dec 2026 05:12:14 GMT  
		Size: 36.8 KB (36815 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:8.19.26` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:2e47b1c95245170bd350e3efec45b6fd840cb02e7682bfa0c247da22464e96d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **568.6 MB (568603589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34f24eb422479f15cefa1724fb4f9649ed9cedcbecc772b3529c1461f8855a81`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:05:12 GMT
RUN ln -sf bash /bin/sh && for iter in 1 2 3 4 5 6 7 8 9 10; do       export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get upgrade -y &&       apt-get install -y --no-install-recommends         ca-certificates curl netcat-openbsd p11-kit unzip zip  &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* &&       exit_code=0 && break ||         exit_code=$? && echo "apt-get error: retry $iter in 10s" && sleep 10;     done;     exit $exit_code # buildkit
# Wed, 02 Dec 2026 05:05:12 GMT
RUN userdel -r ubuntu &&     groupadd -g 1000 elasticsearch &&     useradd --uid 1000 --gid 1000 --home-dir /usr/share/elasticsearch --create-home --shell /bin/bash elasticsearch &&     usermod -aG root elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Wed, 02 Dec 2026 05:05:12 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 05:05:12 GMT
WORKDIR /usr/share/elasticsearch
# Wed, 02 Dec 2026 05:06:11 GMT
COPY --chown=0:0 /usr/share/elasticsearch /usr/share/elasticsearch # buildkit
# Wed, 02 Dec 2026 05:06:12 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 05:06:12 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:06:12 GMT
ENV SHELL=/bin/bash
# Wed, 02 Dec 2026 05:06:12 GMT
COPY bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:06:12 GMT
RUN chmod g=u /etc/passwd &&     chmod 0555 /usr/local/bin/docker-entrypoint.sh &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Wed, 02 Dec 2026 05:06:12 GMT
COPY bin/docker-openjdk /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Wed, 02 Dec 2026 05:06:12 GMT
RUN /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Wed, 02 Dec 2026 05:06:12 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Wed, 02 Dec 2026 05:06:12 GMT
LABEL org.label-schema.build-date=2026-11-19T05:07:06.704032607Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=c4a373185f14fffc55d2c04c3def6368addab03b org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=8.19.26 org.opencontainers.image.created=2026-11-19T05:07:06.704032607Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=c4a373185f14fffc55d2c04c3def6368addab03b org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.26
# Wed, 02 Dec 2026 05:06:12 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:06:12 GMT
CMD ["eswrapper"]
# Wed, 02 Dec 2026 05:06:12 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14b143677243c10df8fd1b3fdeae3cf545d1b756012649f43d8e9f959d3caab6`  
		Last Modified: Wed, 02 Dec 2026 05:06:52 GMT  
		Size: 6.7 MB (6712452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef64ad56074378345251d4f08e042c45e6660de94c1553ef1e733834d57d111a`  
		Last Modified: Wed, 02 Dec 2026 05:06:51 GMT  
		Size: 3.5 KB (3528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f08c5ca6f6ba7cea054041c3c19d44f1c988562570d8fd5b32cad5386a533300`  
		Last Modified: Wed, 02 Dec 2026 05:07:00 GMT  
		Size: 532.7 MB (532662060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:240d0ee7d3bd5caefcbac549d2aee3622a735f8c5218009276e24e23744a0047`  
		Last Modified: Wed, 02 Dec 2026 05:06:51 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddcd0da7e2447465c84cd113fdfcde09b3c5789b6242d91973dc51bd8a26e244`  
		Last Modified: Wed, 02 Dec 2026 05:06:53 GMT  
		Size: 1.7 KB (1714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8b4ee78d38d4316c42d3933bab4063a5d8d49687adb2fec3b91905c9867c5f4`  
		Last Modified: Wed, 02 Dec 2026 05:06:53 GMT  
		Size: 160.7 KB (160687 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae3f4cd4b06e2313418152ba26bba8491605afcb583a6ae2e00dfcbf2db4520b`  
		Last Modified: Wed, 02 Dec 2026 05:06:53 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18f309d1ca642870cc114a00c125dfb753c653f5aab6d4f6921cca693c1bf307`  
		Last Modified: Wed, 02 Dec 2026 05:06:54 GMT  
		Size: 89.2 KB (89232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:8.19.26` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:2671c9e7a8ab7bb0b9c4e7e4b43a50a5dc5fd3e89c846e105a986acbdedc52e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3218692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc0b81b6d592f821daad433d93c02c5815e526a9cb88626a76008e8556076b80`

```dockerfile
```

-	Layers:
	-	`sha256:816a5484b9cb635340108abe457f3e78f3de8a1b71d9cfd18ae5934e87f7b446`  
		Last Modified: Wed, 02 Dec 2026 05:06:51 GMT  
		Size: 3.2 MB (3181675 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8544038634b6abe8819a4a952fe3afc6ce818c6d3048047fdd1da93a28ea99dc`  
		Last Modified: Wed, 02 Dec 2026 05:06:51 GMT  
		Size: 37.0 KB (37017 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.4.10`

```console
$ docker pull elasticsearch@sha256:247ece1b512bb3b06a25faac8ba792f1ecb6b05a80f81c76fb3dca89780bafaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.4.10` - linux; amd64

```console
$ docker pull elasticsearch@sha256:f4278fc3be7a96991a4dac4b7491187e6845410e5b3773986862702a0e77cd74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **864.4 MB (864417642 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94c756092e14e4f1083b8384a38024e8912b5efa0da2d7a826511ebd18a73443`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:13:56 GMT
ENV container oci
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:5cb7687a39a4f280dc8c2ce6e026908ea98f028aa988955d5b8b49ed31713e4f in /      
# Tue, 08 Dec 2026 18:13:57 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:13:57 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:13:27Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:13:27Z" "architecture"="x86_64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:13:27Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:26:25 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:26:25 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Thu, 10 Dec 2026 00:27:50 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 10 Dec 2026 00:27:50 GMT
COPY /bin/tini /bin/tini # buildkit
# Thu, 10 Dec 2026 00:27:50 GMT
WORKDIR /usr/share/elasticsearch
# Thu, 10 Dec 2026 00:28:01 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Thu, 10 Dec 2026 00:28:01 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Thu, 10 Dec 2026 00:28:01 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:28:01 GMT
ENV SHELL=/bin/bash
# Thu, 10 Dec 2026 00:28:01 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:28:01 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Thu, 10 Dec 2026 00:28:01 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Thu, 10 Dec 2026 00:28:01 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Thu, 10 Dec 2026 00:28:01 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Thu, 10 Dec 2026 00:28:01 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 10 Dec 2026 00:28:01 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Thu, 10 Dec 2026 00:28:01 GMT
CMD ["eswrapper"]
# Thu, 10 Dec 2026 00:28:01 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:ebee5880e3eb43ee6b4a396e31b35497ee9a5c1e459700e364367e59580cc002`  
		Last Modified: Tue, 08 Dec 2026 19:57:07 GMT  
		Size: 40.6 MB (40649531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:389d4f1b1b9252f4563f1a7ee8fdbe2fc9789c22c79b27d93037d964b917b6c7`  
		Last Modified: Thu, 10 Dec 2026 00:28:57 GMT  
		Size: 4.4 MB (4384760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23e162483ecef9d8012f17f47036d226d8f525b39b2c18aa38ea75a275a366be`  
		Last Modified: Thu, 10 Dec 2026 00:28:56 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c72b0756cb26b153b62ef496233cbdb94fa038bab4a1499952ba2dc069bcd334`  
		Last Modified: Thu, 10 Dec 2026 00:28:56 GMT  
		Size: 9.5 KB (9530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b471b3ba9612804187d0291d30e50869bf6cbda7fd750e9403326fd8becd6580`  
		Last Modified: Thu, 10 Dec 2026 00:29:11 GMT  
		Size: 819.3 MB (819293405 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c4685457a78c9ef2896e2e226aac3607df2fd8557df0bc4c79173d2d7e9986f`  
		Last Modified: Thu, 10 Dec 2026 00:28:58 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:971e783d718391d3b779b1ca272ef9c3383fa1268a48ec6341b6ad4e79062e40`  
		Last Modified: Thu, 10 Dec 2026 00:28:58 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1dd6063a70c8ce4e0b5adf47fa623886772992dd35e9485a70717dc6b676da5`  
		Last Modified: Thu, 10 Dec 2026 00:28:58 GMT  
		Size: 75.2 KB (75168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d38aecc3a681a5b12c8df6615a75396ebf2aa02305b1cf5712186ba803fe6f7`  
		Last Modified: Thu, 10 Dec 2026 00:28:59 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:ecd1a2605f51996a41cbb74880a633c2b21f21b6aad58633bf7ddce069d66a42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2402598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1874deb6fe64c25fb063231b24d114af2ef8e949ebc9e02a806b1c1e0c7a183`

```dockerfile
```

-	Layers:
	-	`sha256:44e0f6100258e7730004671d517e8baf48fc4fbb5f041d6973edc67fcbac5940`  
		Last Modified: Thu, 10 Dec 2026 00:28:57 GMT  
		Size: 2.4 MB (2368421 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a198c83b7d65cec7ac7d48b9c9ed19d16aad0c4e7075bfd4d50456cc810687a`  
		Last Modified: Thu, 10 Dec 2026 00:28:56 GMT  
		Size: 34.2 KB (34177 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.4.10` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:7d9ccf1d31fa7bf4180fccbafdb3db74d99053d2a981addd77f48d0182ed06c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **709.0 MB (709034132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cc05b515187a64f234d44399e4c06a4ba52336e730ccc4fc4e6ab9299a22ab7`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:14:40 GMT
ENV container oci
# Tue, 08 Dec 2026 18:14:41 GMT
COPY dir:f5a3aae24c08550af393737d50e96520b856fa6947ae3d98a53ff3eddbb6169e in /      
# Tue, 08 Dec 2026 18:14:41 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:14:41 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:14:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:14:06Z" "architecture"="aarch64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:14:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:36 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:25:36 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Thu, 10 Dec 2026 00:26:08 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 10 Dec 2026 00:26:08 GMT
COPY /bin/tini /bin/tini # buildkit
# Thu, 10 Dec 2026 00:26:08 GMT
WORKDIR /usr/share/elasticsearch
# Thu, 10 Dec 2026 00:26:15 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Thu, 10 Dec 2026 00:26:15 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Thu, 10 Dec 2026 00:26:15 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:26:15 GMT
ENV SHELL=/bin/bash
# Thu, 10 Dec 2026 00:26:15 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:26:16 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Thu, 10 Dec 2026 00:26:16 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Thu, 10 Dec 2026 00:26:16 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Thu, 10 Dec 2026 00:26:16 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Thu, 10 Dec 2026 00:26:16 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 10 Dec 2026 00:26:16 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Thu, 10 Dec 2026 00:26:16 GMT
CMD ["eswrapper"]
# Thu, 10 Dec 2026 00:26:16 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5807e83d29b1b099bfb5003e045751f7de41d3e88fa0a9a87651009611a48a7d`  
		Last Modified: Wed, 09 Dec 2026 00:14:09 GMT  
		Size: 38.7 MB (38713391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:543c0c35b056419848d817a6413faf907eff6f1585068e63e3ffb4277d4bdfe5`  
		Last Modified: Thu, 10 Dec 2026 00:27:02 GMT  
		Size: 4.4 MB (4383178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04a71746bf0e6a89442a7d24de39fc0ccb6e93171e03e1df35d406083084cf4e`  
		Last Modified: Thu, 10 Dec 2026 00:27:02 GMT  
		Size: 1.5 KB (1526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6a3285e3fc217f7d7291c819aa6e92912e859530399b1ea45b98bcd45edb8f1`  
		Last Modified: Thu, 10 Dec 2026 00:27:02 GMT  
		Size: 9.1 KB (9098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:630b11fedf3221bfb65d585ce6f90f09c758a0e44ca633e75e74b6d46840dbb3`  
		Last Modified: Thu, 10 Dec 2026 00:27:13 GMT  
		Size: 665.8 MB (665849125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa85a38121b8d5096dedfe55329d7e0d85f2a44a49b56c14447bf465ee14a0b2`  
		Last Modified: Thu, 10 Dec 2026 00:27:03 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbc4795c44810c2519af8f6460ad2e9513e728a79681d5b366fef4c814044572`  
		Last Modified: Thu, 10 Dec 2026 00:27:03 GMT  
		Size: 1.7 KB (1717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:704d53222ca33b0bcb40915eb6822ae2f6f6297379b81b8143434f8441d1263e`  
		Last Modified: Thu, 10 Dec 2026 00:27:03 GMT  
		Size: 74.1 KB (74099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:969ecdf578b4d543f4b3d7083e3edabab2063089a90f2166f03295f30bb38fa5`  
		Last Modified: Thu, 10 Dec 2026 00:27:00 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:27026d692fdfae04174f1ff8496667b58692227b3bc56e88138548ccfa18919d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2401560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30c61297f38a04f9fdd85a99f4eced97a502e0a631d09eabc2a603e6374f1201`

```dockerfile
```

-	Layers:
	-	`sha256:cd33f0676d6c8e9d3b1e4f043827e050b57989b790b648baf7d3c59facfd50d6`  
		Last Modified: Thu, 10 Dec 2026 00:27:02 GMT  
		Size: 2.4 MB (2367201 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c22030fc50b3a7896a434412424a890f465099286dd5e50ebe4e5eb0ce0a320`  
		Last Modified: Thu, 10 Dec 2026 00:27:02 GMT  
		Size: 34.4 KB (34359 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.5.7`

```console
$ docker pull elasticsearch@sha256:ef7bee16bcc0826ea725bfc15c056fcb66db37a6fce6a628bea5eafe3fecbe6c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.5.7` - linux; amd64

```console
$ docker pull elasticsearch@sha256:3548ded80309f4cf8dfd1feb13110c409419ff76bfab8a1c619cf01a10ea50ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **758.3 MB (758304733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:372cb9a849e8ad81b1c2aa5581713d770984dc989e65e95596f10e2145bcdaa5`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:13:56 GMT
ENV container oci
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:5cb7687a39a4f280dc8c2ce6e026908ea98f028aa988955d5b8b49ed31713e4f in /      
# Tue, 08 Dec 2026 18:13:57 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:13:57 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:13:27Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:13:27Z" "architecture"="x86_64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:13:27Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:26:26 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:26:26 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Thu, 10 Dec 2026 00:27:47 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 10 Dec 2026 00:27:47 GMT
COPY /bin/tini /bin/tini # buildkit
# Thu, 10 Dec 2026 00:27:47 GMT
WORKDIR /usr/share/elasticsearch
# Thu, 10 Dec 2026 00:27:57 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Thu, 10 Dec 2026 00:27:57 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Thu, 10 Dec 2026 00:27:57 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:27:57 GMT
ENV SHELL=/bin/bash
# Thu, 10 Dec 2026 00:27:57 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:27:57 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Thu, 10 Dec 2026 00:27:57 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Thu, 10 Dec 2026 00:27:57 GMT
LABEL org.label-schema.build-date=2026-11-19T00:34:54.990835033Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=d16690c781d994379d7d7be885c266543c2f6991 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-19T00:34:54.990835033Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=d16690c781d994379d7d7be885c266543c2f6991 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Thu, 10 Dec 2026 00:27:57 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Elasticsearch description=You know, for search.
# Thu, 10 Dec 2026 00:27:57 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 10 Dec 2026 00:27:57 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Thu, 10 Dec 2026 00:27:57 GMT
CMD ["eswrapper"]
# Thu, 10 Dec 2026 00:27:57 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:ebee5880e3eb43ee6b4a396e31b35497ee9a5c1e459700e364367e59580cc002`  
		Last Modified: Tue, 08 Dec 2026 19:57:07 GMT  
		Size: 40.6 MB (40649531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f689356e9780c603afc6f6a745d18afb12f899eb36e077ba3f05838af38d7b98`  
		Last Modified: Thu, 10 Dec 2026 00:28:52 GMT  
		Size: 4.4 MB (4384776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec40e514a7275da308e18ffa9dd326a15c8c805b7d9c2e6cc2c16ef6f1998f8f`  
		Last Modified: Thu, 10 Dec 2026 00:28:52 GMT  
		Size: 1.5 KB (1531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be2c41ae26d31d4fb5f63265d6ba5d2cf235a264740fb3f81f0c928a7da68913`  
		Last Modified: Thu, 10 Dec 2026 00:28:52 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1fbede6a666aaf7b0ec283a4f38ff89e19845049c4e0df188160afe9bc21494`  
		Last Modified: Thu, 10 Dec 2026 00:29:05 GMT  
		Size: 713.2 MB (713180479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4398af6364e882907a2030ed0b295b558b24827cc98da05de0b2d240cc96556`  
		Last Modified: Thu, 10 Dec 2026 00:28:53 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bbf654b7c78d1a08a6e414a8fb9fc76d7e7c02efc80510ff649a2f9a19de230`  
		Last Modified: Thu, 10 Dec 2026 00:28:53 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e0bdb9bea4d101e6a2ec2f7a15db71f4f9e9919bfaf83d210ee9d10d2bac158`  
		Last Modified: Thu, 10 Dec 2026 00:28:54 GMT  
		Size: 75.2 KB (75167 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf1149e462143bfd5b6db04fe9e2229e80e221a3f04137fd81bd04f8b855690`  
		Last Modified: Thu, 10 Dec 2026 00:28:55 GMT  
		Size: 1.7 KB (1696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.7` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:dbb90881ad51c720bc742354b9751ae2bf0ce9e9ae7098c0a00c755f8d708754
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2455043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c99341e91166b0647ada712c9863cd6cf103ad3c9ef755184b839bca08f99739`

```dockerfile
```

-	Layers:
	-	`sha256:332e53d14b9d370ea1714e4e7b43929da90fce5e880dee03d4d87d7c76665563`  
		Last Modified: Thu, 10 Dec 2026 00:28:52 GMT  
		Size: 2.4 MB (2420135 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5f0d1425793e4c3f746d95755966030375a38b476207a4585323c5567e4d869`  
		Last Modified: Thu, 10 Dec 2026 00:28:52 GMT  
		Size: 34.9 KB (34908 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.5.7` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:1045f7d1317b6988d0b945b6c666f3b48cac74a3f17b823be5651d163d31fa4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **602.9 MB (602850729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfbf15c7f015977d4559e3e98c514e0fb1f86c9870d2dd762c0a51615cad04c9`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:14:40 GMT
ENV container oci
# Tue, 08 Dec 2026 18:14:41 GMT
COPY dir:f5a3aae24c08550af393737d50e96520b856fa6947ae3d98a53ff3eddbb6169e in /      
# Tue, 08 Dec 2026 18:14:41 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:14:41 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:14:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:14:06Z" "architecture"="aarch64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:14:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:37 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:25:37 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Thu, 10 Dec 2026 00:26:10 GMT
ENV ELASTIC_CONTAINER=true
# Thu, 10 Dec 2026 00:26:10 GMT
COPY /bin/tini /bin/tini # buildkit
# Thu, 10 Dec 2026 00:26:10 GMT
WORKDIR /usr/share/elasticsearch
# Thu, 10 Dec 2026 00:26:16 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Thu, 10 Dec 2026 00:26:16 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Thu, 10 Dec 2026 00:26:16 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:26:16 GMT
ENV SHELL=/bin/bash
# Thu, 10 Dec 2026 00:26:16 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:26:16 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Thu, 10 Dec 2026 00:26:16 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Thu, 10 Dec 2026 00:26:16 GMT
LABEL org.label-schema.build-date=2026-11-19T00:34:54.990835033Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=d16690c781d994379d7d7be885c266543c2f6991 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-19T00:34:54.990835033Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=d16690c781d994379d7d7be885c266543c2f6991 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Thu, 10 Dec 2026 00:26:16 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Elasticsearch description=You know, for search.
# Thu, 10 Dec 2026 00:26:16 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Thu, 10 Dec 2026 00:26:16 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Thu, 10 Dec 2026 00:26:16 GMT
CMD ["eswrapper"]
# Thu, 10 Dec 2026 00:26:16 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5807e83d29b1b099bfb5003e045751f7de41d3e88fa0a9a87651009611a48a7d`  
		Last Modified: Wed, 09 Dec 2026 00:14:09 GMT  
		Size: 38.7 MB (38713391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec116221af8b9618b257231ab1a0fc4bc81f4d9ad9cb520e6c1e278fb7fee99a`  
		Last Modified: Thu, 10 Dec 2026 00:26:58 GMT  
		Size: 4.4 MB (4383160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0f9927f3364ba2a821159607f6b3b8ac9f4ae6eb5b13828bcdce7821aa6c07f`  
		Last Modified: Thu, 10 Dec 2026 00:26:57 GMT  
		Size: 1.5 KB (1532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21a47d1af0de7c4f97233d127c23cea4671bc367ca5a7b1e2d0895c8092a979c`  
		Last Modified: Thu, 10 Dec 2026 00:26:57 GMT  
		Size: 9.1 KB (9100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdf8b2907513689de983534b15f7a59322c8bcb985ec9f4ae73775c8f4e372d`  
		Last Modified: Thu, 10 Dec 2026 00:27:07 GMT  
		Size: 559.7 MB (559665726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b60e770db6210b783a1ab534231f4b73ed26fffa1ffead5cd44e86b9f2ad842d`  
		Last Modified: Thu, 10 Dec 2026 00:26:58 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efcd4ffef672f3573db7ea31333b87f1463d3a0cf3f9fb913e58e999eb8ec9ca`  
		Last Modified: Thu, 10 Dec 2026 00:26:59 GMT  
		Size: 1.7 KB (1719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:030ee9c8a6bbf18e10f1947f6cb222bc0e83d229e750caf51fe3e0679721727d`  
		Last Modified: Thu, 10 Dec 2026 00:26:59 GMT  
		Size: 74.1 KB (74103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:969ecdf578b4d543f4b3d7083e3edabab2063089a90f2166f03295f30bb38fa5`  
		Last Modified: Thu, 10 Dec 2026 00:27:00 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.7` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:1be5fd2de3b81e2e26d8bcb799a30a823cdcfef9f56f93be5ba0cfc203a7aefb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2454004 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15b66416771ede62c61b33658e22807ac6bbbd40603e95ce66199bfca4557653`

```dockerfile
```

-	Layers:
	-	`sha256:a1ced780f2e41dacb96c39cec97fe0d8b86d6992b5cdcaf1a8625ccdbfbf43c6`  
		Last Modified: Thu, 10 Dec 2026 00:26:57 GMT  
		Size: 2.4 MB (2418915 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7a8aff4b49945a12a2d160820830c7af7fd73684eb1e8c06dddbd1aac6dd72d`  
		Last Modified: Thu, 10 Dec 2026 00:26:57 GMT  
		Size: 35.1 KB (35089 bytes)  
		MIME: application/vnd.in-toto+json
