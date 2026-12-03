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
$ docker pull elasticsearch@sha256:8d16815a3f9a6dc218366ef79295b373acc079e28fbafa896635e61d63c1aefe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.4.10` - linux; amd64

```console
$ docker pull elasticsearch@sha256:f7dc434acf884f49e95e6bbb78fec4a66c7234ee9f1adc3dd2adc3959d8dc0dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **864.4 MB (864428844 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:420b7910fda451ca28018647bdcf452034524ea260acc4bda9af287c57079950`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:34:34 GMT
ENV container oci
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:cefea1640d0cd83c49def4d0e273690664ab18d6cc555c6b6ac5c59329f13d3e in /      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:34:35 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:34:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:34:11Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:34:11Z" "architecture"="x86_64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:34:11Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:58:02 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:58:02 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Wed, 02 Dec 2026 19:58:40 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 19:58:40 GMT
COPY /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 19:58:40 GMT
WORKDIR /usr/share/elasticsearch
# Wed, 02 Dec 2026 19:58:51 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Wed, 02 Dec 2026 19:58:51 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Wed, 02 Dec 2026 19:58:51 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:58:51 GMT
ENV SHELL=/bin/bash
# Wed, 02 Dec 2026 19:58:51 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:58:52 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Wed, 02 Dec 2026 19:58:52 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Wed, 02 Dec 2026 19:58:52 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Wed, 02 Dec 2026 19:58:52 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Wed, 02 Dec 2026 19:58:52 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Wed, 02 Dec 2026 19:58:52 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:58:52 GMT
CMD ["eswrapper"]
# Wed, 02 Dec 2026 19:58:52 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5d3b226ccf0962059e5eaf6a827e3a8da54d0f61f702c8841c3976d1c3047f2`  
		Last Modified: Wed, 02 Dec 2026 19:59:47 GMT  
		Size: 4.4 MB (4383788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0889cf9f7f3375545820e6cc40aa8527f7e0d4512c87ca55749306fb2cf794ee`  
		Last Modified: Wed, 02 Dec 2026 19:59:47 GMT  
		Size: 1.5 KB (1531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c9b6603cab4db03f6be9ff9c52d8adb441f309f979ce4ce68f6dbfe5b80bfaa`  
		Last Modified: Wed, 02 Dec 2026 19:59:47 GMT  
		Size: 9.5 KB (9531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08763b9c3241617693724a41a0d26c5664f40e079b70b3fee2da0bec61a38d40`  
		Last Modified: Wed, 02 Dec 2026 20:00:02 GMT  
		Size: 819.3 MB (819293318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75aebef28efd36f0fcbcebd809b8e22cb675e358a7810f859b237f1be353941b`  
		Last Modified: Wed, 02 Dec 2026 19:59:48 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61a40d91f84c98055ff645cd52d3c5b1ca7c194c7daad5294face9dd2339eeb8`  
		Last Modified: Wed, 02 Dec 2026 19:59:48 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2383f76c4bc2943fbddeaf20f279406e3c9089fefc3e249ac28a101d7d801bbb`  
		Last Modified: Wed, 02 Dec 2026 19:59:48 GMT  
		Size: 75.2 KB (75165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57bda5cd8c40170a4862a9fd6df5e57cf1c145d25950b261a17541ecfefafb5b`  
		Last Modified: Wed, 02 Dec 2026 19:59:49 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:2d7fc5336fdc6089fdf0daac080a9541b761b2a30536664d95ef72ee5c714d93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2402581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3478be5be8c6697751f1a35098adc83c9bf475417a4ac4b3ed5772aafd9941d1`

```dockerfile
```

-	Layers:
	-	`sha256:8e03b541a5ce7d1c9498042a62a09cb5dde7ab252b7aa36816501bbde82ca7f9`  
		Last Modified: Wed, 02 Dec 2026 19:59:47 GMT  
		Size: 2.4 MB (2368405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2662c3562e2704ba461bf953a87b512679e9d0f742e74e9b4995760c6439917e`  
		Last Modified: Wed, 02 Dec 2026 19:59:47 GMT  
		Size: 34.2 KB (34176 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.4.10` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:7ba47803908b2418f61ba39dc7b908b0ff830a97c217e8cf1d48905d06f7830e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **709.1 MB (709062381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f77a7e427b7548ff4f56976dcceb82d06772fc4795a027058ed4daad607b35cc`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:36:27 GMT
ENV container oci
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:200dc58724adb187a6619a367a1d93bd80017990a771b394d66154ae2fbfab55 in /      
# Tue, 01 Dec 2026 21:36:29 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:36:29 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /root/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:35:56Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:35:56Z" "architecture"="aarch64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:35:56Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:55:48 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:55:48 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Wed, 02 Dec 2026 19:56:14 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 19:56:14 GMT
COPY /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 19:56:14 GMT
WORKDIR /usr/share/elasticsearch
# Wed, 02 Dec 2026 19:56:22 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Wed, 02 Dec 2026 19:56:22 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Wed, 02 Dec 2026 19:56:22 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:56:22 GMT
ENV SHELL=/bin/bash
# Wed, 02 Dec 2026 19:56:22 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:56:22 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Wed, 02 Dec 2026 19:56:22 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Wed, 02 Dec 2026 19:56:22 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Wed, 02 Dec 2026 19:56:22 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Wed, 02 Dec 2026 19:56:22 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Wed, 02 Dec 2026 19:56:22 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:56:22 GMT
CMD ["eswrapper"]
# Wed, 02 Dec 2026 19:56:22 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af82cf0d04897172c85aa52ed1d57c9ae48fb8905b20c212c9b216f24ed11fb3`  
		Last Modified: Wed, 02 Dec 2026 19:57:08 GMT  
		Size: 4.4 MB (4382246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38f6f87e8ab024d3b1fcb120feba6f3d7487a99a6f632b2d2cf016dc529a1f35`  
		Last Modified: Wed, 02 Dec 2026 19:57:07 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1996ed1e51d3fd34f6bddc9bae55db6a5c3f45ac90b1eb57f96fd9180376954a`  
		Last Modified: Wed, 02 Dec 2026 19:57:07 GMT  
		Size: 9.1 KB (9099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:822603a5b43ebc8700604cca701c26898465c05ce06be89efd0902cb609616b0`  
		Last Modified: Wed, 02 Dec 2026 19:57:20 GMT  
		Size: 665.8 MB (665848875 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22464bafbe77707891fae40756de025cd4c87a3f92a85caba14dcac5d7c096a3`  
		Last Modified: Wed, 02 Dec 2026 19:57:09 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4de57a23f708b72910d16e4bc244e0f58f532eb08488f092cacf949fb240c3a`  
		Last Modified: Wed, 02 Dec 2026 19:57:09 GMT  
		Size: 1.7 KB (1718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6236965c5abc494da7ffaf60754f433c9a9fda50efc41c4cdffdba245864a01f`  
		Last Modified: Wed, 02 Dec 2026 19:57:09 GMT  
		Size: 74.1 KB (74103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a998fca42c5e89f7b601c3637890482157a70e481e043f20ef41abb688f57cd`  
		Last Modified: Wed, 02 Dec 2026 19:57:10 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:c923e4d1cc920ca64d392dcb89be67594051c8c8119e80536f1d354ef7b62521
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2401543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:528b4ed7be09785b7887fef22fdd373accb374add198db61966b57848d68963e`

```dockerfile
```

-	Layers:
	-	`sha256:3a245735f31062c43e5846256899611811eb3da5003353f496955e599d0e698c`  
		Last Modified: Wed, 02 Dec 2026 19:57:08 GMT  
		Size: 2.4 MB (2367185 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:46d4888dd8c375205aa9aec7173a191973d57135594ba7bbc38f9c49c1bf42bf`  
		Last Modified: Wed, 02 Dec 2026 19:57:07 GMT  
		Size: 34.4 KB (34358 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.5.7`

```console
$ docker pull elasticsearch@sha256:5de5288b464c7bc4445637979d505255fc673fa45ad938ba846badc866c4464d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.5.7` - linux; amd64

```console
$ docker pull elasticsearch@sha256:f7890269fb7d28ee2df4f47fb7c95999d806628ed0a097e75b4c67874ac268f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **758.3 MB (758316053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86fb1c23709463511e0bfb7264304a9f17deb90d931e05ba4823ad9e61d2cce0`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:34:34 GMT
ENV container oci
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:cefea1640d0cd83c49def4d0e273690664ab18d6cc555c6b6ac5c59329f13d3e in /      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:34:35 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:34:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:34:11Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:34:11Z" "architecture"="x86_64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:34:11Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:58:02 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:58:02 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Wed, 02 Dec 2026 19:59:25 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 19:59:25 GMT
COPY /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 19:59:25 GMT
WORKDIR /usr/share/elasticsearch
# Wed, 02 Dec 2026 19:59:35 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Wed, 02 Dec 2026 19:59:35 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Wed, 02 Dec 2026 19:59:35 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:59:35 GMT
ENV SHELL=/bin/bash
# Wed, 02 Dec 2026 19:59:35 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:59:35 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Wed, 02 Dec 2026 19:59:35 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Wed, 02 Dec 2026 19:59:35 GMT
LABEL org.label-schema.build-date=2026-11-19T00:34:54.990835033Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=d16690c781d994379d7d7be885c266543c2f6991 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-19T00:34:54.990835033Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=d16690c781d994379d7d7be885c266543c2f6991 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Wed, 02 Dec 2026 19:59:35 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Elasticsearch description=You know, for search.
# Wed, 02 Dec 2026 19:59:36 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Wed, 02 Dec 2026 19:59:36 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:59:36 GMT
CMD ["eswrapper"]
# Wed, 02 Dec 2026 19:59:36 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba838834b929d719e5346ac666768d4514ae691cc2597e18c687bdfefe7ba74d`  
		Last Modified: Wed, 02 Dec 2026 20:00:30 GMT  
		Size: 4.4 MB (4383795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0889cf9f7f3375545820e6cc40aa8527f7e0d4512c87ca55749306fb2cf794ee`  
		Last Modified: Wed, 02 Dec 2026 19:59:47 GMT  
		Size: 1.5 KB (1531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a038be04246628f2947913644ef87b200675f584fcc8891b424530f2c014a199`  
		Last Modified: Wed, 02 Dec 2026 20:00:29 GMT  
		Size: 9.5 KB (9533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65698bbbec2d942bb0ca504bd504762907321f9b3e99027e0d9d40683a3d8956`  
		Last Modified: Wed, 02 Dec 2026 20:00:45 GMT  
		Size: 713.2 MB (713180510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c3bb0c8c70116219dddc49a5a74f577985a26274cbdf1249933554ca4083a2d`  
		Last Modified: Wed, 02 Dec 2026 20:00:30 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0962771fb9e15209124f60c72d0f12c1de72f3640bc2d3034755eafab6b2082`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1418c32d00d03787e6c2e17acea69dcdc485994915fe7efa0f2bfb5170ab532`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 75.2 KB (75172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8d451ae6115d7f0b3468bb4548cf435f84c436b2bcb3b18b8ca6f08b65788d6`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 1.7 KB (1694 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.7` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:cf1dd6fd2a72530d853a944ac1a3086d0d2b989929f35ffced469e91081c19a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2455026 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:263f18fc15e21ff2f71ab461d9228309a17676e8facd4e9e070f74ea8f01fd02`

```dockerfile
```

-	Layers:
	-	`sha256:119d900facfc16b98efb34650ad5618c64491e98c36953e4a821497007311d20`  
		Last Modified: Wed, 02 Dec 2026 20:00:30 GMT  
		Size: 2.4 MB (2420119 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eef9d72d218253fe46f862cda863062ba886c96b16938d5f9fd9e5ab8db64665`  
		Last Modified: Wed, 02 Dec 2026 20:00:30 GMT  
		Size: 34.9 KB (34907 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.5.7` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:6cd1c9656006a2024ccda74effd89873e7b5a1f66fd438784280da8dcfc38da1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **602.9 MB (602879268 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8976c84cc6652cdd097719fdf0c23ce00512667933043da63524bc32c009b3fe`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:36:27 GMT
ENV container oci
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:200dc58724adb187a6619a367a1d93bd80017990a771b394d66154ae2fbfab55 in /      
# Tue, 01 Dec 2026 21:36:29 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:36:29 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /root/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:35:56Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:35:56Z" "architecture"="aarch64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:35:56Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:55:53 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:55:53 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Wed, 02 Dec 2026 19:56:24 GMT
ENV ELASTIC_CONTAINER=true
# Wed, 02 Dec 2026 19:56:24 GMT
COPY /bin/tini /bin/tini # buildkit
# Wed, 02 Dec 2026 19:56:24 GMT
WORKDIR /usr/share/elasticsearch
# Wed, 02 Dec 2026 19:56:30 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Wed, 02 Dec 2026 19:56:30 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Wed, 02 Dec 2026 19:56:30 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:56:30 GMT
ENV SHELL=/bin/bash
# Wed, 02 Dec 2026 19:56:31 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:56:31 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Wed, 02 Dec 2026 19:56:31 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Wed, 02 Dec 2026 19:56:31 GMT
LABEL org.label-schema.build-date=2026-11-19T00:34:54.990835033Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=d16690c781d994379d7d7be885c266543c2f6991 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-19T00:34:54.990835033Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=d16690c781d994379d7d7be885c266543c2f6991 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Wed, 02 Dec 2026 19:56:31 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Elasticsearch description=You know, for search.
# Wed, 02 Dec 2026 19:56:31 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Wed, 02 Dec 2026 19:56:31 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:56:31 GMT
CMD ["eswrapper"]
# Wed, 02 Dec 2026 19:56:31 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea22ad3c497c2ae281844756ec87d24ccc5315137888335a94cbfc46959b8ba5`  
		Last Modified: Wed, 02 Dec 2026 19:57:12 GMT  
		Size: 4.4 MB (4382274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e346efc959c53fba60a24df4843af828e53cef71132b1c4bd1e4f447208e58f`  
		Last Modified: Wed, 02 Dec 2026 19:57:12 GMT  
		Size: 1.5 KB (1532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5229ec2654cccc61b501ad6e22d9f58719f962d08353c7f8c6e70b9130e80512`  
		Last Modified: Wed, 02 Dec 2026 19:57:12 GMT  
		Size: 9.1 KB (9100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3723b135d33bbf38ecaeab5cf0ad35f3546e0cf84d7f76de0881d6472f2f3ba`  
		Last Modified: Wed, 02 Dec 2026 19:57:24 GMT  
		Size: 559.7 MB (559665728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc08fe7ce946aa8c00051c80e51e884b12ee17c79cc26d3d269251fc8d6e2e97`  
		Last Modified: Wed, 02 Dec 2026 19:57:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d01346456dab20ece82793a78e4df1998128bc77e663610894271ed915018136`  
		Last Modified: Wed, 02 Dec 2026 19:57:13 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09733a26800be649cf1244abd00c8f43969086360417ba29bf22e201717f7688`  
		Last Modified: Wed, 02 Dec 2026 19:57:14 GMT  
		Size: 74.1 KB (74102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30fe82bd9c7bbf2490c09c1422210aed821b1ebd10d79b0e6a72066b2b029c92`  
		Last Modified: Wed, 02 Dec 2026 19:57:14 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.7` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:d5917638270a8c4ce2c3f7bccdb883a7d0591bb3455a78445c7d1dd627333b10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2453988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a16650557b0875b7989c2b77eae723f3b4f1a38d35eeb8c36b5c87b3a576b99`

```dockerfile
```

-	Layers:
	-	`sha256:33250672b175607e0f1810b8dea2a1fd11bbe59f2047d92a81014c26e1f57932`  
		Last Modified: Wed, 02 Dec 2026 19:57:12 GMT  
		Size: 2.4 MB (2418899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:81101433f5bdbc7c6cccdc95795aa1b5e6cf744299a37cfe21a84d9f549dfe37`  
		Last Modified: Wed, 02 Dec 2026 19:57:12 GMT  
		Size: 35.1 KB (35089 bytes)  
		MIME: application/vnd.in-toto+json
