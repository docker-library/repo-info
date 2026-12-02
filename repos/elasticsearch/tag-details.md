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
$ docker pull elasticsearch@sha256:2fc7c38b1953830345075e11d737e2f3421efe70ba847adc88ba336b94ccc8ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.4.10` - linux; amd64

```console
$ docker pull elasticsearch@sha256:135e21ce1a8708dee6a31c7f6c93bb1b298ec81c501243dee391f264d8af2519
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **864.4 MB (864433315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e7c9dd4c8a4513de124ec1d12eaf68e8cd3fd17b37c47ba7ddba68e008046b6`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:00:24 GMT
ENV container oci
# Tue, 01 Dec 2026 05:00:24 GMT
COPY dir:a3c501da010686c881d8ec5dad8b52a94212e6f3e0768453f50ac11c3576e5f3 in /      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:00:25 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T04:59:56Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T04:59:56Z" "architecture"="x86_64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T04:59:56Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:41:19 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:41:19 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Tue, 01 Dec 2026 18:43:03 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:43:03 GMT
COPY /bin/tini /bin/tini # buildkit
# Tue, 01 Dec 2026 18:43:03 GMT
WORKDIR /usr/share/elasticsearch
# Tue, 01 Dec 2026 18:43:13 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Tue, 01 Dec 2026 18:43:14 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Tue, 01 Dec 2026 18:43:14 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:43:14 GMT
ENV SHELL=/bin/bash
# Tue, 01 Dec 2026 18:43:14 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:43:14 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Tue, 01 Dec 2026 18:43:14 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Tue, 01 Dec 2026 18:43:14 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Tue, 01 Dec 2026 18:43:14 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Tue, 01 Dec 2026 18:43:14 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Tue, 01 Dec 2026 18:43:14 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:43:14 GMT
CMD ["eswrapper"]
# Tue, 01 Dec 2026 18:43:14 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9715cadf6db3fefa81ca7182f909dc20899bb507f0a38d2a2e9661fa6a619534`  
		Last Modified: Tue, 01 Dec 2026 18:44:09 GMT  
		Size: 4.4 MB (4385038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f0f48d7fc541eb1a36cb981102ef5fd47a1c2b75066ee949eab0758fae3faff`  
		Last Modified: Tue, 01 Dec 2026 18:44:08 GMT  
		Size: 1.5 KB (1531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a83ddb54c47261bd17d13adfca7ef62d95700667140dbc426dca1f57be2226b`  
		Last Modified: Tue, 01 Dec 2026 18:44:08 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c65deaf06e4f07404236c94aaf76283b7ba16434999f094f1b911c13a97fbbfc`  
		Last Modified: Tue, 01 Dec 2026 18:44:23 GMT  
		Size: 819.3 MB (819293405 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18574830d8abbb769ea8d127b6c961a94d70fc66f8b2a0ebf592e8723bdd6298`  
		Last Modified: Tue, 01 Dec 2026 18:44:09 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29b39c1ea273d1dd8d8180c340e9314c4cb4cdacb939389b41623e9e87258526`  
		Last Modified: Tue, 01 Dec 2026 18:44:09 GMT  
		Size: 1.7 KB (1719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2801a830b25523071a7412efc9d4898a18cfd95291b0e2778c07dea8469f543`  
		Last Modified: Tue, 01 Dec 2026 18:44:10 GMT  
		Size: 75.2 KB (75169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a50a2ed126ccc76b932cd47bc05e819b88d271ce61dd84a00feafc9e819ddf26`  
		Last Modified: Tue, 01 Dec 2026 18:44:11 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:1e4c485aed8b7f43b1fc545141d618a32db0a39577053b4c93f2ecc625bdf91c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2402578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf5afe2d169aa3f8a40e497ad15919ba3210a487838c37f1a924c7ecab152522`

```dockerfile
```

-	Layers:
	-	`sha256:b81164f3ff9d93b91f6cef9b17be1ac1b9c566dd2b710008bae16f831340e69b`  
		Last Modified: Tue, 01 Dec 2026 18:44:08 GMT  
		Size: 2.4 MB (2368401 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5030c0c4f6ae4e8e88ea45f7700521481d61b16b7dfc71e714f6cefe0bb392d`  
		Last Modified: Tue, 01 Dec 2026 18:44:08 GMT  
		Size: 34.2 KB (34177 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.4.10` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:36c30f6b2a3196cc2cdbf660983b35c49900564178a70ca47f6d7b204d383c72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **709.0 MB (709017611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1826c21842c844e45329e3e292a5c6d83b128408d5f2ed72ed669f972f44127`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 01 Dec 2026 05:02:02 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:02:03 GMT
ENV container oci
# Tue, 01 Dec 2026 05:02:04 GMT
COPY dir:7550f7bc2532b914c5a6d11716c73a406849bbcf14db14a4d3aaabccc169a8ce in /      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:02:05 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:02:06 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T05:01:33Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T05:01:33Z" "architecture"="aarch64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T05:01:33Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:40:00 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:40:00 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Tue, 01 Dec 2026 18:41:20 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:41:20 GMT
COPY /bin/tini /bin/tini # buildkit
# Tue, 01 Dec 2026 18:41:20 GMT
WORKDIR /usr/share/elasticsearch
# Tue, 01 Dec 2026 18:41:27 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Tue, 01 Dec 2026 18:41:27 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Tue, 01 Dec 2026 18:41:27 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:41:27 GMT
ENV SHELL=/bin/bash
# Tue, 01 Dec 2026 18:41:27 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:41:27 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Tue, 01 Dec 2026 18:41:27 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Tue, 01 Dec 2026 18:41:27 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Tue, 01 Dec 2026 18:41:27 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Tue, 01 Dec 2026 18:41:27 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Tue, 01 Dec 2026 18:41:27 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:41:27 GMT
CMD ["eswrapper"]
# Tue, 01 Dec 2026 18:41:27 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:e3e337ef990dfa460daa5b9e8c94a38ae44c87e8d995390394806bddb31f8ad9`  
		Last Modified: Tue, 01 Dec 2026 06:14:53 GMT  
		Size: 38.7 MB (38694108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:136cd392e079506835c54be8e0f265d38dc21b6e51d7ab451cda6246ad9a0e09`  
		Last Modified: Tue, 01 Dec 2026 18:42:12 GMT  
		Size: 4.4 MB (4385968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf9c5f1df00f0633fe7eea3c0c54c7c7a38a108b731f728d1d8e5efd32d34d96`  
		Last Modified: Tue, 01 Dec 2026 18:42:12 GMT  
		Size: 1.5 KB (1528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5600768a0ed856f8fabbfae4a5c8b593089058c292942aa26e7b1f7fec81a3cb`  
		Last Modified: Tue, 01 Dec 2026 18:42:12 GMT  
		Size: 9.1 KB (9098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6fd18cb1d744e283e8f221ef389c066f9e268cd0d7ec478c6e1d92ebd2e13c0`  
		Last Modified: Tue, 01 Dec 2026 18:42:32 GMT  
		Size: 665.8 MB (665849094 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a88db576c0c9f73faedf96fe7705496e74ddb7bfa0c7796fea3cf05e6df2a6e0`  
		Last Modified: Tue, 01 Dec 2026 18:42:14 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b43854b587585a6785db0af8d10956b23d77e3429bdeb7b84abb3af98151f92`  
		Last Modified: Tue, 01 Dec 2026 18:42:14 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ac1888b986d9660e477853b8e30870da58c3058df9d25933c8e1ddf8f1f747a`  
		Last Modified: Tue, 01 Dec 2026 18:42:14 GMT  
		Size: 74.1 KB (74098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd76c228ee421ac3eab9a94c6d7115178f69d55ffdb15b7474b1ef303c77e2de`  
		Last Modified: Tue, 01 Dec 2026 18:42:15 GMT  
		Size: 1.7 KB (1696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:98f06531715503f8d067a778d2d2d2e94d58ce4545c5789af4856a00f599cdef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2401540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87fdab9701410b510b887cd0af0bd234119927d3e72b946c81f26715ff8b3ac3`

```dockerfile
```

-	Layers:
	-	`sha256:fc45e9562bd37121858a3735f78b85003a14c9092b8b9ab38e929aea9aaf9b0c`  
		Last Modified: Tue, 01 Dec 2026 18:42:12 GMT  
		Size: 2.4 MB (2367181 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9c053aad60512f4d33fccfdfe2bb496fb1d6ab508fd97f4cf7db7925a7496b96`  
		Last Modified: Tue, 01 Dec 2026 18:42:12 GMT  
		Size: 34.4 KB (34359 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.5.7`

```console
$ docker pull elasticsearch@sha256:d480487c6360c978ffd2a70202ac215bdc0ebababda0d113cf8a9473c992c3fd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.5.7` - linux; amd64

```console
$ docker pull elasticsearch@sha256:d049b3556544477931bbe42111a272f1a821ea2538f2efb5ba9fb084590ed5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **758.3 MB (758320406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:468b240e4fff250c9d2ba40538efb3ebe4fc910768b4d9c0cdb916a6daa88d2f`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:00:24 GMT
ENV container oci
# Tue, 01 Dec 2026 05:00:24 GMT
COPY dir:a3c501da010686c881d8ec5dad8b52a94212e6f3e0768453f50ac11c3576e5f3 in /      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:00:25 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T04:59:56Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T04:59:56Z" "architecture"="x86_64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T04:59:56Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:41:42 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:41:42 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Tue, 01 Dec 2026 18:43:12 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:43:12 GMT
COPY /bin/tini /bin/tini # buildkit
# Tue, 01 Dec 2026 18:43:12 GMT
WORKDIR /usr/share/elasticsearch
# Tue, 01 Dec 2026 18:43:22 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Tue, 01 Dec 2026 18:43:22 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Tue, 01 Dec 2026 18:43:22 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:43:22 GMT
ENV SHELL=/bin/bash
# Tue, 01 Dec 2026 18:43:22 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:43:22 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Tue, 01 Dec 2026 18:43:22 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Tue, 01 Dec 2026 18:43:22 GMT
LABEL org.label-schema.build-date=2026-11-19T00:34:54.990835033Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=d16690c781d994379d7d7be885c266543c2f6991 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-19T00:34:54.990835033Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=d16690c781d994379d7d7be885c266543c2f6991 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Tue, 01 Dec 2026 18:43:22 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Elasticsearch description=You know, for search.
# Tue, 01 Dec 2026 18:43:22 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Tue, 01 Dec 2026 18:43:22 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:43:22 GMT
CMD ["eswrapper"]
# Tue, 01 Dec 2026 18:43:22 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be14fc36df48b04d24ac05a03a3afd5aafe172e2b3a1a6e5795a6ccaaf7f0cec`  
		Last Modified: Tue, 01 Dec 2026 18:44:17 GMT  
		Size: 4.4 MB (4384964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8c6b40dc999043cd85d28696994706e4ba8d8e7c4bb2d9c6c1730327812b3dc`  
		Last Modified: Tue, 01 Dec 2026 18:44:16 GMT  
		Size: 1.5 KB (1528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3862372a6a14e667c461ce81e2c0587a86b09c86ca96e9490abcfd1018374d58`  
		Last Modified: Tue, 01 Dec 2026 18:44:17 GMT  
		Size: 9.5 KB (9530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fd10836f1ce8b64c29b78e66e134db5b9eab33bfd4d667e5f905a6517196e2a`  
		Last Modified: Tue, 01 Dec 2026 18:44:30 GMT  
		Size: 713.2 MB (713180582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:868c4fc80a96f28eaa7590d3fec083415b818b4e2e0d3e6fb6c2010a1c57b902`  
		Last Modified: Tue, 01 Dec 2026 18:44:18 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe563e6cab684d8a38b3a85b74a54f9ed54e48f3c594bd872894a5f1f1876b44`  
		Last Modified: Tue, 01 Dec 2026 18:44:18 GMT  
		Size: 1.7 KB (1718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7ee6f4fb343e272cb6dbda091600a9328398692e4a87d70b6839d2e6972f404`  
		Last Modified: Tue, 01 Dec 2026 18:44:18 GMT  
		Size: 75.2 KB (75162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57941ff82c2b86929cd393f7f986118734c8acbceee7198058a8ecd72831eec1`  
		Last Modified: Tue, 01 Dec 2026 18:44:19 GMT  
		Size: 1.7 KB (1697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.7` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:c056204c6968f139c01a693abd0654e12ff3942264c04d125eac42b3a8452bcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2455021 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a1510eea82623a73702a575f22b1f42deadfb78037901b94fa28bd5d9ef0ee`

```dockerfile
```

-	Layers:
	-	`sha256:7eedad9fbf7999626e1de30febcbad5e8cc2ada894610cf4cef626f8fe407b3d`  
		Last Modified: Tue, 01 Dec 2026 18:44:17 GMT  
		Size: 2.4 MB (2420115 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2cd82b2a837e54d3a560918ced7f97e14a388cccb757971dd6487bed062c3112`  
		Last Modified: Tue, 01 Dec 2026 18:44:17 GMT  
		Size: 34.9 KB (34906 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.5.7` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:4c0d8ea0f34e4edf1db571d887f931a25f68d590925fef91212656c226ebeb49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **602.8 MB (602834123 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84a7e6c0f6c09ad6f865d0da689121cb1439e906cd5b11299b43605fe1962108`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Tue, 01 Dec 2026 05:02:02 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:02:03 GMT
ENV container oci
# Tue, 01 Dec 2026 05:02:04 GMT
COPY dir:7550f7bc2532b914c5a6d11716c73a406849bbcf14db14a4d3aaabccc169a8ce in /      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:02:05 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:02:06 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T05:01:33Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T05:01:33Z" "architecture"="aarch64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T05:01:33Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:40:21 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:40:21 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Tue, 01 Dec 2026 18:41:34 GMT
ENV ELASTIC_CONTAINER=true
# Tue, 01 Dec 2026 18:41:34 GMT
COPY /bin/tini /bin/tini # buildkit
# Tue, 01 Dec 2026 18:41:34 GMT
WORKDIR /usr/share/elasticsearch
# Tue, 01 Dec 2026 18:41:41 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Tue, 01 Dec 2026 18:41:41 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Tue, 01 Dec 2026 18:41:41 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:41:41 GMT
ENV SHELL=/bin/bash
# Tue, 01 Dec 2026 18:41:41 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:41:41 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Tue, 01 Dec 2026 18:41:41 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Tue, 01 Dec 2026 18:41:41 GMT
LABEL org.label-schema.build-date=2026-11-19T00:34:54.990835033Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=d16690c781d994379d7d7be885c266543c2f6991 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-19T00:34:54.990835033Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=d16690c781d994379d7d7be885c266543c2f6991 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Tue, 01 Dec 2026 18:41:41 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Elasticsearch description=You know, for search.
# Tue, 01 Dec 2026 18:41:41 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Tue, 01 Dec 2026 18:41:41 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:41:41 GMT
CMD ["eswrapper"]
# Tue, 01 Dec 2026 18:41:41 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:e3e337ef990dfa460daa5b9e8c94a38ae44c87e8d995390394806bddb31f8ad9`  
		Last Modified: Tue, 01 Dec 2026 06:14:53 GMT  
		Size: 38.7 MB (38694108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ae04e0cf291593a1e3793007c877b7b1f6c5901c720d8a3be35378780b519eb`  
		Last Modified: Tue, 01 Dec 2026 18:42:22 GMT  
		Size: 4.4 MB (4385934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a0fbc308d65b9674647be6563d742191cca28a46673f3244ce1fd4eb27e25dc`  
		Last Modified: Tue, 01 Dec 2026 18:42:21 GMT  
		Size: 1.5 KB (1527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c3f562c5a6fdb4c9d2e4b0ecc48ab03e4ecfc47d9fd3ae42105eecd07ac7095`  
		Last Modified: Tue, 01 Dec 2026 18:42:21 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45596d3f372a1175adfd42fa9456807dcc404f8a046c55c7d8ee1a2c9c157f2f`  
		Last Modified: Tue, 01 Dec 2026 18:42:31 GMT  
		Size: 559.7 MB (559665636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d25215712ada8b451bc267fc88e19e0e52777044416dffd1db303eb4eb64bdc`  
		Last Modified: Tue, 01 Dec 2026 18:42:23 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd504cbe94a1a7b6c097df31da8570f77a71b0142ff5719e2bcacb11842b37a`  
		Last Modified: Tue, 01 Dec 2026 18:42:22 GMT  
		Size: 1.7 KB (1719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03e7c59db3950b17e073291d313757ca363e7d58075e7ea7f340befe3ffd6028`  
		Last Modified: Tue, 01 Dec 2026 18:42:23 GMT  
		Size: 74.1 KB (74103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94bb808385b7adadd13cf28fcea7db2d640bfaa4afd9b0ffb025f0c2d283610f`  
		Last Modified: Tue, 01 Dec 2026 18:42:24 GMT  
		Size: 1.7 KB (1694 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.7` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:9b555f833630435171d51a46f26ac22dfe53b3c25fb5b5ac5d215bd69f226430
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2453984 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a258fe464e138c232933ad24a6fe2451d25fad528dd0ad7cd0cde6f20c9c4a4`

```dockerfile
```

-	Layers:
	-	`sha256:4c9131e3d4b0ad8b3e42c0fe2f279a0d3a4b6bc016e1fd6901be4c07224fc9b4`  
		Last Modified: Tue, 01 Dec 2026 18:42:22 GMT  
		Size: 2.4 MB (2418895 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af7c791054dfa856155b51ee62802d390da5663de4d250e12bc571b40fed3ee7`  
		Last Modified: Tue, 01 Dec 2026 18:42:21 GMT  
		Size: 35.1 KB (35089 bytes)  
		MIME: application/vnd.in-toto+json
