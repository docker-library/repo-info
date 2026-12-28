<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `elasticsearch`

-	[`elasticsearch:8.19.27`](#elasticsearch81927)
-	[`elasticsearch:9.5.9`](#elasticsearch959)
-	[`elasticsearch:9.6.0`](#elasticsearch960)

## `elasticsearch:8.19.27`

```console
$ docker pull elasticsearch@sha256:b29ebb6edd0288fe6be7483eeeebaf08a4c8f356051a13e5fcceb30ca53c5c35
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:8.19.27` - linux; amd64

```console
$ docker pull elasticsearch@sha256:12e1482d937b25b64991f90011ac4ad3c06b8768bea20e63091ec068bd418957
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **728.3 MB (728255779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e8b55cb5b878c3dcd7dbc57a730afe22dbdca4c4aa2ed368aea2594d83328cb`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:05:41 GMT
RUN ln -sf bash /bin/sh && for iter in 1 2 3 4 5 6 7 8 9 10; do       export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get upgrade -y &&       apt-get install -y --no-install-recommends         ca-certificates curl netcat-openbsd p11-kit unzip zip  &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* &&       exit_code=0 && break ||         exit_code=$? && echo "apt-get error: retry $iter in 10s" && sleep 10;     done;     exit $exit_code # buildkit
# Sat, 26 Dec 2026 23:05:41 GMT
RUN userdel -r ubuntu &&     groupadd -g 1000 elasticsearch &&     useradd --uid 1000 --gid 1000 --home-dir /usr/share/elasticsearch --create-home --shell /bin/bash elasticsearch &&     usermod -aG root elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Sat, 26 Dec 2026 23:05:41 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:05:41 GMT
WORKDIR /usr/share/elasticsearch
# Sat, 26 Dec 2026 23:07:07 GMT
COPY --chown=0:0 /usr/share/elasticsearch /usr/share/elasticsearch # buildkit
# Sat, 26 Dec 2026 23:07:07 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:07:07 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:07:07 GMT
ENV SHELL=/bin/bash
# Sat, 26 Dec 2026 23:07:07 GMT
COPY bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Sat, 26 Dec 2026 23:07:07 GMT
RUN chmod g=u /etc/passwd &&     chmod 0555 /usr/local/bin/docker-entrypoint.sh &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Sat, 26 Dec 2026 23:07:07 GMT
COPY bin/docker-openjdk /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Sat, 26 Dec 2026 23:07:08 GMT
RUN /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Sat, 26 Dec 2026 23:07:08 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Sat, 26 Dec 2026 23:07:08 GMT
LABEL org.label-schema.build-date=2026-12-16T22:08:04.419103622Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=5d1577a0c2f953c0d874566f035376d893662d3b org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=8.19.27 org.opencontainers.image.created=2026-12-16T22:08:04.419103622Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=5d1577a0c2f953c0d874566f035376d893662d3b org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.27
# Sat, 26 Dec 2026 23:07:08 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Sat, 26 Dec 2026 23:07:08 GMT
CMD ["eswrapper"]
# Sat, 26 Dec 2026 23:07:08 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1f1bc4206591ff616a62f32d03f9b65f88c3a024dc3e1584028eacae71e58f`  
		Last Modified: Sat, 26 Dec 2026 23:08:43 GMT  
		Size: 14.1 MB (14135981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c789bdbf31fec544a43e54968939272fdc1b0b697700e16d9ccb4811009e37a1`  
		Last Modified: Sat, 26 Dec 2026 23:08:42 GMT  
		Size: 3.5 KB (3527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9834b14af47e18d840aacf9134ace4a4f8916d889e2f405e0e3e8d5bd49b5cab`  
		Last Modified: Sat, 26 Dec 2026 23:08:55 GMT  
		Size: 684.1 MB (684055545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb2be0e60acbb095394655aaf7f7d7c24b60896255c5474d32594d68ecb80db4`  
		Last Modified: Sat, 26 Dec 2026 23:08:42 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82a87af01a092909ff545ea0a4a2f5f4bc4291436af699d6295024891fa778e5`  
		Last Modified: Sat, 26 Dec 2026 23:08:44 GMT  
		Size: 1.7 KB (1714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:908405b6ecf98d7a3751acbdf55a20c082d5bbb9f73ca1f97603de50c0141776`  
		Last Modified: Sat, 26 Dec 2026 23:08:44 GMT  
		Size: 164.0 KB (163985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfbd4c2180faa0eefef8dc93e93a80ce25285aed0a007154d6b9211596a68298`  
		Last Modified: Sat, 26 Dec 2026 23:08:44 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d8687533f0af29ee3730c79b274658121c6879cf9a8bd89b60c65984f9f5982`  
		Last Modified: Sat, 26 Dec 2026 23:08:45 GMT  
		Size: 89.2 KB (89234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:8.19.27` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:4a14ac44f3f1345d3af061602048410e213a4aa428934fef69bfae0efbbe48ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.5 MB (3533733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ceaa0f1ec96d9ac5d29445eb66b516ebaadeaeefdb94d58280bbe1b635f64c24`

```dockerfile
```

-	Layers:
	-	`sha256:f66619271b1baf34b6ef6da5d5ca3e23ebd3562fd40562448150e2cbbe38ed7b`  
		Last Modified: Sat, 26 Dec 2026 23:08:42 GMT  
		Size: 3.5 MB (3496909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58171807e487e45f1747e07b2f6fd657d8840e5f76cabdad4f78f6cedd79bdc7`  
		Last Modified: Sat, 26 Dec 2026 23:08:42 GMT  
		Size: 36.8 KB (36824 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:8.19.27` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:e2790c5902e8249c93cd333acbc1a63358bbe15f71bcea4ff5af2643303309d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **576.0 MB (576049069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8cec05f1fc47a8ec85d881c04c0da57020c7d9eb2ff58c2eb7119f70229de6d2`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:07:55 GMT
RUN ln -sf bash /bin/sh && for iter in 1 2 3 4 5 6 7 8 9 10; do       export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get upgrade -y &&       apt-get install -y --no-install-recommends         ca-certificates curl netcat-openbsd p11-kit unzip zip  &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* &&       exit_code=0 && break ||         exit_code=$? && echo "apt-get error: retry $iter in 10s" && sleep 10;     done;     exit $exit_code # buildkit
# Sat, 26 Dec 2026 23:07:55 GMT
RUN userdel -r ubuntu &&     groupadd -g 1000 elasticsearch &&     useradd --uid 1000 --gid 1000 --home-dir /usr/share/elasticsearch --create-home --shell /bin/bash elasticsearch &&     usermod -aG root elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Sat, 26 Dec 2026 23:07:55 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:07:55 GMT
WORKDIR /usr/share/elasticsearch
# Sat, 26 Dec 2026 23:08:29 GMT
COPY --chown=0:0 /usr/share/elasticsearch /usr/share/elasticsearch # buildkit
# Sat, 26 Dec 2026 23:08:29 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:08:29 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:08:29 GMT
ENV SHELL=/bin/bash
# Sat, 26 Dec 2026 23:08:29 GMT
COPY bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Sat, 26 Dec 2026 23:08:29 GMT
RUN chmod g=u /etc/passwd &&     chmod 0555 /usr/local/bin/docker-entrypoint.sh &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Sat, 26 Dec 2026 23:08:29 GMT
COPY bin/docker-openjdk /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Sat, 26 Dec 2026 23:08:29 GMT
RUN /etc/ca-certificates/update.d/docker-openjdk # buildkit
# Sat, 26 Dec 2026 23:08:29 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Sat, 26 Dec 2026 23:08:29 GMT
LABEL org.label-schema.build-date=2026-12-16T22:08:04.419103622Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=5d1577a0c2f953c0d874566f035376d893662d3b org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=8.19.27 org.opencontainers.image.created=2026-12-16T22:08:04.419103622Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=5d1577a0c2f953c0d874566f035376d893662d3b org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.27
# Sat, 26 Dec 2026 23:08:29 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Sat, 26 Dec 2026 23:08:29 GMT
CMD ["eswrapper"]
# Sat, 26 Dec 2026 23:08:29 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b583115eb088c8ebdbd1b49f94c75d2a36de990b956852414cf2f203a35a4503`  
		Last Modified: Sat, 26 Dec 2026 23:09:43 GMT  
		Size: 13.9 MB (13868093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49c59907af3415158fb17ed53a4435c31c145e6257f6e7ffe33489abaa04f60a`  
		Last Modified: Sat, 26 Dec 2026 23:09:42 GMT  
		Size: 3.5 KB (3527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75463b1c89c081cdc3c2c339d4dc65a40343ca36a441b0276d04462d564793be`  
		Last Modified: Sat, 26 Dec 2026 23:09:52 GMT  
		Size: 532.9 MB (532948611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12ae6fd49376cfd42a6515bdf8e82df90d6eb40e24fe0b19f69ab1f185353545`  
		Last Modified: Sat, 26 Dec 2026 23:09:42 GMT  
		Size: 9.1 KB (9102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:875d7b84f1adb204b8389e70c173c7d1342531059e42ed9c50544b539e4a1190`  
		Last Modified: Sat, 26 Dec 2026 23:09:43 GMT  
		Size: 1.7 KB (1718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a939387f30f262cc2ac3c6b6cae6aafac9694ff12e9b819591b9095c60514e3`  
		Last Modified: Sat, 26 Dec 2026 23:09:43 GMT  
		Size: 160.6 KB (160630 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de83bad02fc2286d714e571f26a217822241bbc1f0953ffb37d374e17010c385`  
		Last Modified: Sat, 26 Dec 2026 23:09:44 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2313806984c9a5b65dfd26cf5a1d18f3a7d225f2329093b0d545a1b3151f65a`  
		Last Modified: Sat, 26 Dec 2026 23:09:44 GMT  
		Size: 89.2 KB (89237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:8.19.27` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:7ccfcd88f8eea7f7c262ac750643badbdfb6d9ff2c338e126a4bd13a69769206
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.5 MB (3534349 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eeb6853962bc7ec60288ed5101cd11b8c205da5f74e85af8a14451dc8149c49`

```dockerfile
```

-	Layers:
	-	`sha256:a900b084a9ccf1e76ce34e1b6e2aedbe41fdb038c63209d6fdf34ae50f7af20e`  
		Last Modified: Sat, 26 Dec 2026 23:09:42 GMT  
		Size: 3.5 MB (3497322 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf5670e1a22cd09402f460494149db1f6aaea8d8f0168854f1b9e79605350091`  
		Last Modified: Sat, 26 Dec 2026 23:09:42 GMT  
		Size: 37.0 KB (37027 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.5.9`

```console
$ docker pull elasticsearch@sha256:6b7f2fdc9f50a8278b7ae6967ca404197f8b9fcef3c7b401f1aefc1d154107e2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.5.9` - linux; amd64

```console
$ docker pull elasticsearch@sha256:b5ccb022a7608d813759a36ea23baafcf057852b5868b1bfb710398635cc12dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **789.4 MB (789436078 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a7cd858af482879a59ca52e3cec19c736d616ff686cf67f3e0dafbe666cd461`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:31:18 GMT
ENV container oci
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:29db2d2b79cfd6de3042c74ec749d5593d91365014a0536c93a5da8f78bce4a2 in /      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:31:19 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:31:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:30:59Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:30:59Z" "architecture"="x86_64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:30:59Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:51:14 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:51:14 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Mon, 28 Dec 2026 21:52:36 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:52:36 GMT
COPY /bin/tini /bin/tini # buildkit
# Mon, 28 Dec 2026 21:52:36 GMT
WORKDIR /usr/share/elasticsearch
# Mon, 28 Dec 2026 21:52:46 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Mon, 28 Dec 2026 21:52:46 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Mon, 28 Dec 2026 21:52:46 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:52:46 GMT
ENV SHELL=/bin/bash
# Mon, 28 Dec 2026 21:52:47 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:52:47 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Mon, 28 Dec 2026 21:52:47 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Mon, 28 Dec 2026 21:52:47 GMT
LABEL org.label-schema.build-date=2026-12-17T18:35:01.855831647Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=1bafa8e5d61acbf87d126443807d3bf50e694aab org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-17T18:35:01.855831647Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=1bafa8e5d61acbf87d126443807d3bf50e694aab org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9
# Mon, 28 Dec 2026 21:52:47 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.9 release=1 summary=Elasticsearch description=You know, for search.
# Mon, 28 Dec 2026 21:52:47 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Mon, 28 Dec 2026 21:52:47 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:52:47 GMT
CMD ["eswrapper"]
# Mon, 28 Dec 2026 21:52:47 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:477582e6ff4f295902c717c31803ee981e87ea59aff4baf523676f83077d5c39`  
		Last Modified: Mon, 28 Dec 2026 21:54:13 GMT  
		Size: 4.4 MB (4388927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f943f882e2a0f2c89111368dc7bd1630a669ab9dc579fc636523e36e7732ef3`  
		Last Modified: Mon, 28 Dec 2026 21:54:13 GMT  
		Size: 1.5 KB (1529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8599ab5e8695d54f459b70c63dbc78bf0332b4fdeb137dda49c4723c4a6d683`  
		Last Modified: Mon, 28 Dec 2026 21:54:13 GMT  
		Size: 9.5 KB (9533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a38a3c27a307149bbfba38c1bcdee00a0e814862ae49eec98f17e3684d7b843`  
		Last Modified: Mon, 28 Dec 2026 21:54:27 GMT  
		Size: 744.3 MB (744307653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e4e67356461f2af99f9b96b22cbce5ffa38c82582539235507e10d1cd64d6d2`  
		Last Modified: Mon, 28 Dec 2026 21:54:14 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:382d67b5e9c7bbaac6570e5a1d6b9f07965fccedae47ba23c20b317a15a58671`  
		Last Modified: Mon, 28 Dec 2026 21:54:14 GMT  
		Size: 1.7 KB (1721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c8d0957ab9c724c873d4af72bdc1dcc6f4e2f10843ef56a3e2790b787c86f9a`  
		Last Modified: Mon, 28 Dec 2026 21:54:15 GMT  
		Size: 75.2 KB (75175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c64c051b90981365b94e23f9c755161cf664472c0bf712c9d1c87ab2eef972a3`  
		Last Modified: Mon, 28 Dec 2026 21:54:15 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.9` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:5782fd20fd7f7b727c24d1b71a07cbecd7d75ff7ae6df2bb84cadd13f255124e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2993449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e2350818607e7724ee8074263178d8ea30f3a67a73a1b512cafb44a14ba9d0f`

```dockerfile
```

-	Layers:
	-	`sha256:5c74c3c01890c4aa0b993a1c4cfff6b7bb024ef809e2472ae2540c0bfa7523cc`  
		Last Modified: Mon, 28 Dec 2026 21:54:14 GMT  
		Size: 3.0 MB (2956913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9af1c03eae87fad2f882cc2ceac880b804b12ccb141585a1f0795168175ea809`  
		Last Modified: Mon, 28 Dec 2026 21:54:13 GMT  
		Size: 36.5 KB (36536 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.5.9` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:acc3a19c676f33f147a058a8221e12542b28f146d40e2f19b42ba29d6da5d639
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **632.9 MB (632943254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:046c2a9eff4162b413ac9901ca24d7609439009dcd33332813e75de5a6240061`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:33:57 GMT
ENV container oci
# Wed, 23 Dec 2026 07:33:58 GMT
COPY dir:17a3f5c7a298dfd30c47529a3157f1486dac5e13e9541a993a50176bf23f028d in /      
# Wed, 23 Dec 2026 07:33:58 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:33:59 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:33:35Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:33:35Z" "architecture"="aarch64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:33:35Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:49:37 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:49:38 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Mon, 28 Dec 2026 21:50:52 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:50:52 GMT
COPY /bin/tini /bin/tini # buildkit
# Mon, 28 Dec 2026 21:50:52 GMT
WORKDIR /usr/share/elasticsearch
# Mon, 28 Dec 2026 21:50:59 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Mon, 28 Dec 2026 21:50:59 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Mon, 28 Dec 2026 21:50:59 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:50:59 GMT
ENV SHELL=/bin/bash
# Mon, 28 Dec 2026 21:50:59 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:50:59 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Mon, 28 Dec 2026 21:50:59 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Mon, 28 Dec 2026 21:50:59 GMT
LABEL org.label-schema.build-date=2026-12-17T18:35:01.855831647Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=1bafa8e5d61acbf87d126443807d3bf50e694aab org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-17T18:35:01.855831647Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=1bafa8e5d61acbf87d126443807d3bf50e694aab org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9
# Mon, 28 Dec 2026 21:50:59 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.9 release=1 summary=Elasticsearch description=You know, for search.
# Mon, 28 Dec 2026 21:50:59 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Mon, 28 Dec 2026 21:50:59 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:50:59 GMT
CMD ["eswrapper"]
# Mon, 28 Dec 2026 21:50:59 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30fba12b4dc65e5b72314b75c372fce2963fcb57535eef43c879126edd696635`  
		Last Modified: Mon, 28 Dec 2026 21:52:21 GMT  
		Size: 4.4 MB (4382870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b46452aeb2f4faaf928eef580b332c73ec324dc0f92d6bd77f57c38e5a0ebc5a`  
		Last Modified: Mon, 28 Dec 2026 21:52:20 GMT  
		Size: 1.5 KB (1531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c64281ff5d4d8c29e58fc704502f612d348cffefb622597bc08c2b6e1ea1460`  
		Last Modified: Mon, 28 Dec 2026 21:52:20 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b365288e9e7216811576a9dd25eacb14db4c29ce5423764c0373291a79f63f`  
		Last Modified: Mon, 28 Dec 2026 21:52:30 GMT  
		Size: 589.7 MB (589693289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5d35aa1d5644a6255a1de21b58ba8d44c53633281a4c2ddc600f60ce3ac1105`  
		Last Modified: Mon, 28 Dec 2026 21:52:22 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4489fc23b084ef44a8f058233a5b6fa033f37128eb13c3373dfcfc4071964a87`  
		Last Modified: Mon, 28 Dec 2026 21:52:22 GMT  
		Size: 1.7 KB (1718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82873321fddc19d1500d6a27a1e7519ca5341caace3178bca7eafdc128b845af`  
		Last Modified: Mon, 28 Dec 2026 21:52:22 GMT  
		Size: 74.2 KB (74195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e8df8cd706607bb36e9078c3815f49c7fcd9bda8df08e7a306562a6d8c07782`  
		Last Modified: Mon, 28 Dec 2026 21:52:23 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.9` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:3e7d7c4ed74427af5e200647ef422cca65779edfdc7f9ad779f64bf894ed9141
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2992412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73824c0d7c4c2886418678ee0863ad0a0b1968d92c0c647f16026dbc65bfe8c3`

```dockerfile
```

-	Layers:
	-	`sha256:002b70427cebcc74e838267c371ffc50eec23dbbd35777785a4d7512105fbad9`  
		Last Modified: Mon, 28 Dec 2026 21:52:21 GMT  
		Size: 3.0 MB (2955693 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17b409bc2712ff3fdcd904f198c1a7eab37ca4a4664de98df45805fa5a7907ad`  
		Last Modified: Mon, 28 Dec 2026 21:52:21 GMT  
		Size: 36.7 KB (36719 bytes)  
		MIME: application/vnd.in-toto+json

## `elasticsearch:9.6.0`

```console
$ docker pull elasticsearch@sha256:3ed9b972c2697a9de184b7f554428f568269b4fbc5c1b6cbafb3449b0f60abe8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.6.0` - linux; amd64

```console
$ docker pull elasticsearch@sha256:e21fea1903d618f2e7a05736f66a7610c56c0c2ed5ce62a5ad8cea4fafd58804
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **766.0 MB (766035339 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8662606b16712e50467e73ccb0caacb0e9c980f54850cb714345e7e9b0718eab`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:31:18 GMT
ENV container oci
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:29db2d2b79cfd6de3042c74ec749d5593d91365014a0536c93a5da8f78bce4a2 in /      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:31:19 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:31:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:30:59Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:30:59Z" "architecture"="x86_64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:30:59Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:51:17 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:51:17 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Mon, 28 Dec 2026 21:51:57 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:51:57 GMT
COPY /bin/tini /bin/tini # buildkit
# Mon, 28 Dec 2026 21:51:57 GMT
WORKDIR /usr/share/elasticsearch
# Mon, 28 Dec 2026 21:52:07 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Mon, 28 Dec 2026 21:52:07 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Mon, 28 Dec 2026 21:52:07 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:52:07 GMT
ENV SHELL=/bin/bash
# Mon, 28 Dec 2026 21:52:07 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:52:07 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Mon, 28 Dec 2026 21:52:07 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Mon, 28 Dec 2026 21:52:07 GMT
LABEL org.label-schema.build-date=2026-12-01T21:35:14.664057884Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T21:35:14.664057884Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Mon, 28 Dec 2026 21:52:07 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Elasticsearch description=You know, for search.
# Mon, 28 Dec 2026 21:52:07 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Mon, 28 Dec 2026 21:52:07 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:52:07 GMT
CMD ["eswrapper"]
# Mon, 28 Dec 2026 21:52:07 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68ae6d585bd3234d58d035b8af20a4b897d9811f6001b31d7e75f3845a527d05`  
		Last Modified: Mon, 28 Dec 2026 21:53:40 GMT  
		Size: 4.4 MB (4388960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc35cb85977c12e18fbe0f5eff4bc9ad4f6eda0ef09292008f952ca53fce0cd9`  
		Last Modified: Mon, 28 Dec 2026 21:53:40 GMT  
		Size: 1.5 KB (1526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:322c60558a6652f00c5b3513f905dcf4646c6397187eaafa3214041887d1a901`  
		Last Modified: Mon, 28 Dec 2026 21:53:40 GMT  
		Size: 9.5 KB (9530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cce2ac37e1f7b51483cad527961696ebe6443fa6ef7540f7d41351ebd98b1de2`  
		Last Modified: Mon, 28 Dec 2026 21:53:51 GMT  
		Size: 720.9 MB (720906884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be91103bdebfa1baeae5aa8c1dbb72c23c6092d60b46493539c77813e761359c`  
		Last Modified: Mon, 28 Dec 2026 21:53:41 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bca59e3831183cdf8a7e7a66d681dfb309ca032b8fb2399af78746b6d2aa8fa`  
		Last Modified: Mon, 28 Dec 2026 21:53:41 GMT  
		Size: 1.7 KB (1721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bbadb370d9dee07dc864ff19e383911c8e589425db86c1a14c1ad9d2c1d3b12`  
		Last Modified: Mon, 28 Dec 2026 21:53:41 GMT  
		Size: 75.2 KB (75177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd905f8f0c233a851c3fd8e42604c16c3e70927edcd168e393ae28db1c4a7a16`  
		Last Modified: Mon, 28 Dec 2026 21:53:42 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.6.0` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:ad97a9acf9647cb983ce5bed89d91e3393b7067d2713122a416445434a9afe7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2820931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27b3454439cbfa07c95338f49c02cd15f042728b59251bbea83bf7cf407e5fda`

```dockerfile
```

-	Layers:
	-	`sha256:9df0a4a453912bfb856daebf5289f34bf2953b694ec5b75310f2caaa6bc6b16c`  
		Last Modified: Mon, 28 Dec 2026 21:53:40 GMT  
		Size: 2.8 MB (2786023 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e47f6fd0c6eeb915a7c5d9b52343137fe68019190267ea0ed8fe2273a566d3f`  
		Last Modified: Mon, 28 Dec 2026 21:53:40 GMT  
		Size: 34.9 KB (34908 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.6.0` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:37c34064d51e64aa0621d51606937a677e74416b202f15cf0a887a919aaa679c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **609.6 MB (609587044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74c4946a01aa13f930acb43fe258489e79d4152c7410bbc86547cd946be91ffd`
-	Entrypoint: `["\/bin\/tini","--","\/usr\/local\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["eswrapper"]`

```dockerfile
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:33:57 GMT
ENV container oci
# Wed, 23 Dec 2026 07:33:58 GMT
COPY dir:17a3f5c7a298dfd30c47529a3157f1486dac5e13e9541a993a50176bf23f028d in /      
# Wed, 23 Dec 2026 07:33:58 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:33:59 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:33:35Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:33:35Z" "architecture"="aarch64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:33:35Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:49:36 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:49:36 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Mon, 28 Dec 2026 21:50:38 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:50:38 GMT
COPY /bin/tini /bin/tini # buildkit
# Mon, 28 Dec 2026 21:50:38 GMT
WORKDIR /usr/share/elasticsearch
# Mon, 28 Dec 2026 21:50:45 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Mon, 28 Dec 2026 21:50:45 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Mon, 28 Dec 2026 21:50:45 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:50:45 GMT
ENV SHELL=/bin/bash
# Mon, 28 Dec 2026 21:50:45 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:50:45 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Mon, 28 Dec 2026 21:50:45 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Mon, 28 Dec 2026 21:50:45 GMT
LABEL org.label-schema.build-date=2026-12-01T21:35:14.664057884Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T21:35:14.664057884Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=652adcbb4f0ec11fa3948fb0a1a1192149dcc5cf org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Mon, 28 Dec 2026 21:50:45 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Elasticsearch description=You know, for search.
# Mon, 28 Dec 2026 21:50:45 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Mon, 28 Dec 2026 21:50:45 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:50:45 GMT
CMD ["eswrapper"]
# Mon, 28 Dec 2026 21:50:45 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f9ac60a28cd51ac2e43f8032197aff8ae33a5393b6d99f7520567aee706208c`  
		Last Modified: Mon, 28 Dec 2026 21:52:07 GMT  
		Size: 4.4 MB (4382909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef3fd396c060126a30046c8a5d435cda097e2a77d936e6dda021936da7d83fbe`  
		Last Modified: Mon, 28 Dec 2026 21:52:06 GMT  
		Size: 1.5 KB (1527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c639936c88b2109ca38f6c71bd911b84c680059c241b9d36e8701eba4a374884`  
		Last Modified: Mon, 28 Dec 2026 21:52:06 GMT  
		Size: 9.1 KB (9102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc98e6b0087f953e996a9589dfbe02779114fd3eeb866362b8d3ac77dbd729dc`  
		Last Modified: Mon, 28 Dec 2026 21:52:17 GMT  
		Size: 566.3 MB (566337046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adac1fff5d79c68826ca9a79bd5fddc86e41cd3cb2eb39d0006f7e60dcd7235c`  
		Last Modified: Mon, 28 Dec 2026 21:52:07 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d27c20f3a87d57d7b9778b24c1d64a4f73dd2a7c88172bd75a9cc186c292dc4`  
		Last Modified: Mon, 28 Dec 2026 21:52:08 GMT  
		Size: 1.7 KB (1719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beba591bd86d939a6babbe5a3361560c308a3d8e68bd0bc3b014657faf04a7bd`  
		Last Modified: Mon, 28 Dec 2026 21:52:08 GMT  
		Size: 74.2 KB (74194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c16c59fc9ca45e6c96c3530f28fefb583eee252e427ebffca795edfc87c5600`  
		Last Modified: Mon, 28 Dec 2026 21:52:09 GMT  
		Size: 1.7 KB (1695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.6.0` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:cfa66cfa7e7208deaeb40c519263ec4c1b420a503026a72cde4960bc6b1dbbf4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2819893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a595684a21e542a3834c4a63f0128a3992fc0f98f3bb3491e41b5e494018b39e`

```dockerfile
```

-	Layers:
	-	`sha256:9dccee03a1acf8a4750ba3a433001fd88086cbc83f0b000bcc9858fe9b7fcdc1`  
		Last Modified: Mon, 28 Dec 2026 21:52:07 GMT  
		Size: 2.8 MB (2784803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7388bdd34b41141592a330104ed35828391f760ae87982c3e5000e0dd4c4494`  
		Last Modified: Mon, 28 Dec 2026 21:52:06 GMT  
		Size: 35.1 KB (35090 bytes)  
		MIME: application/vnd.in-toto+json
