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
$ docker pull elasticsearch@sha256:4944773fba92dbd0d0811caa730090c6b4764bd7b088254ed5143404ecc7f981
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.4.10` - linux; amd64

```console
$ docker pull elasticsearch@sha256:27ac9bceb6bd239005047e584bd8b1c4a47079b4dd3eab9202d94b575335afe7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **864.4 MB (864403377 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b6a7d51edc802c06d91de1cafe6a4eb436b7585f998d778b1b22039c95c1084`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:54:16 GMT
ENV container oci
# Thu, 10 Dec 2026 05:54:16 GMT
COPY dir:dc3fe4d7676ff4ed49f02b81ee826539e4d56e9e65f5cd990533271e6efe8e2a in /      
# Thu, 10 Dec 2026 05:54:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:54:17 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /root/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:53:54Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:53:54Z" "architecture"="x86_64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:53:54Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:30:35 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:35 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 11 Dec 2026 00:31:14 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:31:14 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:31:14 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 11 Dec 2026 00:31:25 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:31:25 GMT
ENV SHELL=/bin/bash
# Fri, 11 Dec 2026 00:31:25 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 11 Dec 2026 00:31:25 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Fri, 11 Dec 2026 00:31:25 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 11 Dec 2026 00:31:25 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:31:25 GMT
CMD ["eswrapper"]
# Fri, 11 Dec 2026 00:31:25 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ea841f1a3b98064660f6ae579a23adbe1a460c071916e5aaffe141b3d11f8e4`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 4.4 MB (4386683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60fb31992b632d40c507efe323ca8b1965d01ca775a4caacf77353c8dcacd42`  
		Last Modified: Fri, 11 Dec 2026 00:32:18 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dad0498ccbc57ab72c55df8616457b7f0fa746675b5ebba55102558a9b685426`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 9.5 KB (9531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10411983c86fc2af64980eba22f23f2d7b3614f27a25c672d01b09699287303f`  
		Last Modified: Fri, 11 Dec 2026 00:32:38 GMT  
		Size: 819.3 MB (819293322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e80c48a03a6bf6980982d07e468c5390eed934803714fd58e2bc62aab28592a`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecefa17bf287cc953c2bb28f9883450326ddd7c554afdec31d686f5af88eb212`  
		Last Modified: Fri, 11 Dec 2026 00:32:22 GMT  
		Size: 1.7 KB (1719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1cae67d2de059b654023cd52041f593eff474537f2c50347436bc703742ea69`  
		Last Modified: Fri, 11 Dec 2026 00:32:22 GMT  
		Size: 75.2 KB (75165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5c61942fea8e1741547ff240ff41fe051f9faaba2b98e0448470e8aa75c58d0`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 1.7 KB (1696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:41414fd12c4efa6870e80f665b6377948dfd329a1762bd88dc8a6bd879efa356
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2402616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f41b5ffb17b09eece7aa19ff68010ed0f68785b3ab8829b9c4caa2a387193bf`

```dockerfile
```

-	Layers:
	-	`sha256:ab7c129bdb5b2c892e13930932b1fe025ff7cdbed045010f271290db41892bfc`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 2.4 MB (2368439 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06b6aaf86bd70e3d7e0eb096504f67d98681faf13fc12d23f2f1f588494f1f04`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 34.2 KB (34177 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.4.10` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:b6195dca057b71d9b8db987add794e5eab47a83122662233a3d0463dd2aec596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **709.0 MB (709024600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d712a45aaeb7ec5f784060aa9b6cba124471f657cd5275767aea7654dc0eda7`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:05 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:06 GMT
COPY dir:e50ed8a899bf9693035484c8eaa748344b86db8a61acd8e3a2747b8a954eede1 in /      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:07 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:54:32Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:54:32Z" "architecture"="aarch64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:54:32Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:29:44 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:29:44 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 11 Dec 2026 00:30:47 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:30:47 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:30:48 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 11 Dec 2026 00:30:55 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:30:55 GMT
ENV SHELL=/bin/bash
# Fri, 11 Dec 2026 00:30:55 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 11 Dec 2026 00:30:55 GMT
LABEL org.label-schema.build-date=2026-11-19T15:36:13.710096684Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.4.10 org.opencontainers.image.created=2026-11-19T15:36:13.710096684Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=598c938bcfcbc648b9446ade1367c6aadb7fd369 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.4.10
# Fri, 11 Dec 2026 00:30:55 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.4.10 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 11 Dec 2026 00:30:55 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:30:55 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:55 GMT
CMD ["eswrapper"]
# Fri, 11 Dec 2026 00:30:55 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c287f475f3b41c1e0a694fe36aea94bdd812be2e39f3614b1ccd1a75616c6fc9`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 4.4 MB (4379472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa32022f13e0e226ac24d5672da69b83cd6aeb4f010734347efe8fe199d3726b`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8e94a345bcf676a21e11fe0a246aaad35610391b95b4ac628e9d0db9cae405f`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8a2911bc7b3630d1939e2d61d1e0c3f2e26d6aa9ab38f2e69682dc9909c067`  
		Last Modified: Fri, 11 Dec 2026 00:31:56 GMT  
		Size: 665.8 MB (665848999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:878258956aa9ecd2456fe8e4dcc20692fc5bb8df7daded0e499042cc554b3e8b`  
		Last Modified: Fri, 11 Dec 2026 00:31:42 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23d025d56325f20bca450ad5170f6e8898a38a1e0ffc8f68a6abf51ae6db0278`  
		Last Modified: Fri, 11 Dec 2026 00:31:42 GMT  
		Size: 1.7 KB (1721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a28ae6b2acc58e4ededce652d6c2afc292bd4b29387efd2f81c7fe3cb4f6c6e9`  
		Last Modified: Fri, 11 Dec 2026 00:31:43 GMT  
		Size: 74.1 KB (74104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af3497df03af1c356b657b15fb288718c15ac788521ef368b0cebacf223f067d`  
		Last Modified: Fri, 11 Dec 2026 00:31:43 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.4.10` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:236aec075dbfddccc3c309baf9f9039066cd771df5e8ded8738d9def4842fa48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2401578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2791472176d1f9680e11ec1a104499122aaca779c05e3d35954794b647025360`

```dockerfile
```

-	Layers:
	-	`sha256:81fa25a452d972303b0c2a1cfbf85b37522618d91eb89de25bf190d6c8ac2d7f`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 2.4 MB (2367219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d777c45efd2c9e5f958e8d407c69578b3b50998afc0a9282a163f3324abf3885`  
		Last Modified: Fri, 11 Dec 2026 00:31:41 GMT  
		Size: 34.4 KB (34359 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.5.7`

```console
$ docker pull elasticsearch@sha256:6a49bc82dbe14b1619032578b0769e0ae56f0ddec5e4fe9e3eea1bf468e22500
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.5.7` - linux; amd64

```console
$ docker pull elasticsearch@sha256:083abf399333ba09d073bb99248335a9ef35acd29077cdecb5921d152c27d104
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **758.3 MB (758290524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:586f720e174ef6001ab2d82671e5d78af1a3d78661dd9b8c7276da869859cf0b`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:54:16 GMT
ENV container oci
# Thu, 10 Dec 2026 05:54:16 GMT
COPY dir:dc3fe4d7676ff4ed49f02b81ee826539e4d56e9e65f5cd990533271e6efe8e2a in /      
# Thu, 10 Dec 2026 05:54:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:54:17 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /root/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:53:54Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:53:54Z" "architecture"="x86_64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:53:54Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:30:35 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:35 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 11 Dec 2026 00:31:15 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:31:15 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:31:15 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 11 Dec 2026 00:31:25 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:31:25 GMT
ENV SHELL=/bin/bash
# Fri, 11 Dec 2026 00:31:25 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 11 Dec 2026 00:31:25 GMT
LABEL org.label-schema.build-date=2026-11-19T00:34:54.990835033Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=d16690c781d994379d7d7be885c266543c2f6991 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-19T00:34:54.990835033Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=d16690c781d994379d7d7be885c266543c2f6991 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Fri, 11 Dec 2026 00:31:25 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 11 Dec 2026 00:31:25 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:31:25 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:31:25 GMT
CMD ["eswrapper"]
# Fri, 11 Dec 2026 00:31:25 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dd6ef7362c20ef503fcfe1737cfd13abe558c4d63e660a68b2b5c06aa28c742`  
		Last Modified: Fri, 11 Dec 2026 00:32:18 GMT  
		Size: 4.4 MB (4386700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60fb31992b632d40c507efe323ca8b1965d01ca775a4caacf77353c8dcacd42`  
		Last Modified: Fri, 11 Dec 2026 00:32:18 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70f5516496add391e017e7f319ac9d0c98cbe88541009b619534bead6896da08`  
		Last Modified: Fri, 11 Dec 2026 00:32:18 GMT  
		Size: 9.5 KB (9531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:749d4252cf14003796e2b1cad956378ee08cacba15969ec565e294b1da6ee876`  
		Last Modified: Fri, 11 Dec 2026 00:32:32 GMT  
		Size: 713.2 MB (713180450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a7cb9c197c8a2693ef289926929fe79b8a7dd6c624d9452ee8330cfd3b0a5f4`  
		Last Modified: Fri, 11 Dec 2026 00:32:19 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b66697cc26814312df52f9d366beca5a001096a26d9241f26d54e9decc66fb5b`  
		Last Modified: Fri, 11 Dec 2026 00:32:19 GMT  
		Size: 1.7 KB (1718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7de03c75ae00f9ba91adbd534933cf2358d25aea139f86fc96a9e7c851328548`  
		Last Modified: Fri, 11 Dec 2026 00:32:20 GMT  
		Size: 75.2 KB (75169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5c61942fea8e1741547ff240ff41fe051f9faaba2b98e0448470e8aa75c58d0`  
		Last Modified: Fri, 11 Dec 2026 00:32:21 GMT  
		Size: 1.7 KB (1696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.7` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:1e3138ebb1a86255e0ef8e6e85affa175f6af2f6e33f929e47e419d50ee9d654
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2455061 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fda88f1636a3a017c095dd9beb028454d28a658a8d0ce8d7a81f66474b8515e1`

```dockerfile
```

-	Layers:
	-	`sha256:549bc523f2159352dcfc957c2422c711846afffe227c414c302545f0e6b858c1`  
		Last Modified: Fri, 11 Dec 2026 00:32:18 GMT  
		Size: 2.4 MB (2420153 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:054574b4f8a63b7d09b9bc4f40aaae5db157ce2372bcfc7832bcae5c35a83d72`  
		Last Modified: Fri, 11 Dec 2026 00:32:18 GMT  
		Size: 34.9 KB (34908 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.5.7` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:3d2f639259e1d9ee26c94879ac4ae860cca7a509db2b3aceab08b34ace42802d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **602.8 MB (602841249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0bfd49861a662cbea3da9ebea2553038aa145c5ac982c3405a30804fd52fec4`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:05 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:06 GMT
COPY dir:e50ed8a899bf9693035484c8eaa748344b86db8a61acd8e3a2747b8a954eede1 in /      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:07 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:54:32Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:54:32Z" "architecture"="aarch64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:54:32Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:30:16 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:17 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Fri, 11 Dec 2026 00:30:56 GMT
ENV ELASTIC_CONTAINER=true
# Fri, 11 Dec 2026 00:30:56 GMT
COPY /bin/tini /bin/tini # buildkit
# Fri, 11 Dec 2026 00:30:56 GMT
WORKDIR /usr/share/elasticsearch
# Fri, 11 Dec 2026 00:31:02 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Fri, 11 Dec 2026 00:31:02 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Fri, 11 Dec 2026 00:31:02 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:31:02 GMT
ENV SHELL=/bin/bash
# Fri, 11 Dec 2026 00:31:02 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:31:02 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Fri, 11 Dec 2026 00:31:02 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Fri, 11 Dec 2026 00:31:02 GMT
LABEL org.label-schema.build-date=2026-11-19T00:34:54.990835033Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=d16690c781d994379d7d7be885c266543c2f6991 org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.7 org.opencontainers.image.created=2026-11-19T00:34:54.990835033Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=d16690c781d994379d7d7be885c266543c2f6991 org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.7
# Fri, 11 Dec 2026 00:31:02 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.7 release=1 summary=Elasticsearch description=You know, for search.
# Fri, 11 Dec 2026 00:31:02 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Fri, 11 Dec 2026 00:31:02 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:31:02 GMT
CMD ["eswrapper"]
# Fri, 11 Dec 2026 00:31:02 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f295fbb5606d52f6aa77347494f7c9916c195843af4cdcda8b4626de3c996a0a`  
		Last Modified: Fri, 11 Dec 2026 00:31:44 GMT  
		Size: 4.4 MB (4379468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddc7be326be3bf5e2001e7a557096d04164a4a798816f7ce9874917d55766579`  
		Last Modified: Fri, 11 Dec 2026 00:31:44 GMT  
		Size: 1.5 KB (1528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05764f7ebaf91e8c881a20555ef04ffdbf898594882eb41cc05ad110200dbbee`  
		Last Modified: Fri, 11 Dec 2026 00:31:44 GMT  
		Size: 9.1 KB (9102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4169aaa4d599cf3f17c7f78709da8a89d84306924f07d2f02815473d0f31355a`  
		Last Modified: Fri, 11 Dec 2026 00:31:55 GMT  
		Size: 559.7 MB (559665660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf40efd90a13f07ec1f94d3f78349e7e238cafeb6f2a1f68164f42fa0f8f1204`  
		Last Modified: Fri, 11 Dec 2026 00:31:45 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36f568ac87ff8fb16289eec07a7114809a38fa2faaaffae060e84fc38ca01a61`  
		Last Modified: Fri, 11 Dec 2026 00:31:46 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a10fbf011106a238e97242d44ba5febaa659c50410320b4fcfb57cf5b75280e`  
		Last Modified: Fri, 11 Dec 2026 00:31:46 GMT  
		Size: 74.1 KB (74098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1842ad3b640431568dd22257fc71bb2ed75c0890e3d9ad69adda1f1457a70e6e`  
		Last Modified: Fri, 11 Dec 2026 00:31:47 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.7` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:4ddd2ac3642ef274cc1c96a6f5c013ad98df5c40216875e5e8b149620026b5f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2454023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35af395c4a8113b028af87da8e3589ab92219e607f3fef87115a327b4d60f009`

```dockerfile
```

-	Layers:
	-	`sha256:40728228bbfecc9a3d990f2d6dcfaff52e160b4b0b40a0f66e75286e8c4d8c30`  
		Last Modified: Fri, 11 Dec 2026 00:31:44 GMT  
		Size: 2.4 MB (2418933 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f49e3067fab2a039b5660432c06d51332d77de0ca97f8ea02d60832ea8afc094`  
		Last Modified: Fri, 11 Dec 2026 00:31:44 GMT  
		Size: 35.1 KB (35090 bytes)  
		MIME: application/vnd.in-toto+json
