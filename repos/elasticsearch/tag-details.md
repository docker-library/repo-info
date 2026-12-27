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
$ docker pull elasticsearch@sha256:d8e439b92b69304cc8f9f1d969799f366574854b2d120b043bd0252c8a65cddd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `elasticsearch:9.5.9` - linux; amd64

```console
$ docker pull elasticsearch@sha256:5a4e3cb63be733d24e3f292152b729e8a59b5a0160d0a45c78e313b5b5198b80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **790.1 MB (790085638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a2cab1de2ebe7d43734cb22e61c68b24f65ea49ce7f9716b5e0ec0ff7b9a35b`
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
# Sat, 26 Dec 2026 23:05:23 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Sat, 26 Dec 2026 23:05:24 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Sat, 26 Dec 2026 23:06:47 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:06:47 GMT
COPY /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:06:47 GMT
WORKDIR /usr/share/elasticsearch
# Sat, 26 Dec 2026 23:06:58 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Sat, 26 Dec 2026 23:06:58 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Sat, 26 Dec 2026 23:06:58 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:06:58 GMT
ENV SHELL=/bin/bash
# Sat, 26 Dec 2026 23:06:58 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Sat, 26 Dec 2026 23:06:58 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Sat, 26 Dec 2026 23:06:58 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Sat, 26 Dec 2026 23:06:58 GMT
LABEL org.label-schema.build-date=2026-12-17T18:35:01.855831647Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=1bafa8e5d61acbf87d126443807d3bf50e694aab org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-17T18:35:01.855831647Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=1bafa8e5d61acbf87d126443807d3bf50e694aab org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9
# Sat, 26 Dec 2026 23:06:58 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.9 release=1 summary=Elasticsearch description=You know, for search.
# Sat, 26 Dec 2026 23:06:58 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Sat, 26 Dec 2026 23:06:58 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Sat, 26 Dec 2026 23:06:58 GMT
CMD ["eswrapper"]
# Sat, 26 Dec 2026 23:06:58 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eed395e2ed32123370883b62d6215681813cfc8fcb81eac9ad1082d3074ead2f`  
		Last Modified: Sat, 26 Dec 2026 23:08:42 GMT  
		Size: 5.1 MB (5058686 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65caf2636f02c3a2498b4bf4441996596910aec81fd0de3f13d40804f6817428`  
		Last Modified: Sat, 26 Dec 2026 23:08:42 GMT  
		Size: 1.5 KB (1539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f17e8e98e36ba5b93d966ecec8e569c3688bfeabe13a51e9d81e809cceaaa84`  
		Last Modified: Sat, 26 Dec 2026 23:08:42 GMT  
		Size: 9.5 KB (9532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29fa915bf5b2d21239d37f175c87270a4621a85fa90a25859abbc31c69da338e`  
		Last Modified: Sat, 26 Dec 2026 23:08:56 GMT  
		Size: 744.3 MB (744307702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4df9420cea3ab047db7e6ddf1a130f7070d614dc6394c97db3f6c129ffa06ee4`  
		Last Modified: Sat, 26 Dec 2026 23:08:43 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f16d75aac94a3708dc104b2c2dad9c8ef53a2ab46e819d9ae36b6846b7b92799`  
		Last Modified: Sat, 26 Dec 2026 23:08:43 GMT  
		Size: 1.7 KB (1718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc18d9b7e8228a46e21d3edb5f9708091cc65d755597dc934282dcc78e2622da`  
		Last Modified: Sat, 26 Dec 2026 23:08:43 GMT  
		Size: 75.2 KB (75178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91507a11dbcb318dd668d667b040f157d003550693a2be725e6add10b3635b48`  
		Last Modified: Sat, 26 Dec 2026 23:08:44 GMT  
		Size: 1.7 KB (1696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.9` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:4ebe604164f11b1e778d70d3d8314df005144690132853973ec9ed9f956739e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2993448 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa5d2fab6c15037fa21cc1239b332303839e94cf003310cda6c6f4594bfb5b36`

```dockerfile
```

-	Layers:
	-	`sha256:fe46cb83a300cbc31288aabaf07412259eddfa26896c700b93ad580d5df425d0`  
		Last Modified: Sat, 26 Dec 2026 23:08:42 GMT  
		Size: 3.0 MB (2956911 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64b667c07efebfde1a4099000fb2df6c84ef034bdb6d0ce9cd35b631a82fbf08`  
		Last Modified: Sat, 26 Dec 2026 23:08:42 GMT  
		Size: 36.5 KB (36537 bytes)  
		MIME: application/vnd.in-toto+json

### `elasticsearch:9.5.9` - linux; arm64 variant v8

```console
$ docker pull elasticsearch@sha256:2d8af34ec00f62f847029d659b1652af51ebb8bf4b22374cb7081ba213b612c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **633.6 MB (633589555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82aeb5e80f0d100fe38744fc47b8794d57233f9ef495b67281ba399bb7d269a8`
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
# Sat, 26 Dec 2026 23:07:41 GMT
RUN microdnf install --setopt=tsflags=nodocs -y     nc shadow-utils tar zip unzip findutils procps-ng &&     microdnf clean all # buildkit
# Sat, 26 Dec 2026 23:07:41 GMT
RUN groupadd -g 1000 elasticsearch &&     adduser -u 1000 -g 1000 -G 0 -d /usr/share/elasticsearch elasticsearch &&     chown -R 0:0 /usr/share/elasticsearch # buildkit
# Sat, 26 Dec 2026 23:08:13 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:08:13 GMT
COPY /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:08:13 GMT
WORKDIR /usr/share/elasticsearch
# Sat, 26 Dec 2026 23:08:20 GMT
COPY --chown=0:0 /usr/share/elasticsearch . # buildkit
# Sat, 26 Dec 2026 23:08:20 GMT
RUN ln -sf /etc/pki/ca-trust/extracted/java/cacerts jdk/lib/security/cacerts # buildkit
# Sat, 26 Dec 2026 23:08:20 GMT
ENV PATH=/usr/share/elasticsearch/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:08:20 GMT
ENV SHELL=/bin/bash
# Sat, 26 Dec 2026 23:08:20 GMT
COPY --chmod=0555 bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh # buildkit
# Sat, 26 Dec 2026 23:08:21 GMT
RUN chmod g=u /etc/passwd &&     find / -xdev -perm -4000 -exec chmod ug-s {} + &&     chmod 0775 /usr/share/elasticsearch &&     chown elasticsearch bin config config/jvm.options.d data logs plugins # buildkit
# Sat, 26 Dec 2026 23:08:21 GMT
EXPOSE map[9200/tcp:{} 9300/tcp:{}]
# Sat, 26 Dec 2026 23:08:21 GMT
LABEL org.label-schema.build-date=2026-12-17T18:35:01.855831647Z org.label-schema.license=Elastic-License-2.0 org.label-schema.name=Elasticsearch org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/elasticsearch org.label-schema.usage=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.label-schema.vcs-ref=1bafa8e5d61acbf87d126443807d3bf50e694aab org.label-schema.vcs-url=https://github.com/elastic/elasticsearch org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-17T18:35:01.855831647Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html org.opencontainers.image.licenses=Elastic-License-2.0 org.opencontainers.image.revision=1bafa8e5d61acbf87d126443807d3bf50e694aab org.opencontainers.image.source=https://github.com/elastic/elasticsearch org.opencontainers.image.title=Elasticsearch org.opencontainers.image.url=https://www.elastic.co/products/elasticsearch org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9
# Sat, 26 Dec 2026 23:08:21 GMT
LABEL name=Elasticsearch maintainer=infra@elastic.co vendor=Elastic version=9.5.9 release=1 summary=Elasticsearch description=You know, for search.
# Sat, 26 Dec 2026 23:08:21 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Sat, 26 Dec 2026 23:08:21 GMT
ENTRYPOINT ["/bin/tini" "--" "/usr/local/bin/docker-entrypoint.sh"]
# Sat, 26 Dec 2026 23:08:21 GMT
CMD ["eswrapper"]
# Sat, 26 Dec 2026 23:08:21 GMT
USER 1000:0
```

-	Layers:
	-	`sha256:5f8d6b2dd9d71cfe62b9227cff517920591c9872c1edae3068bd3c5e4b24870a`  
		Last Modified: Thu, 17 Dec 2026 09:50:00 GMT  
		Size: 38.7 MB (38749836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82a1d209e1214295e40fbf3adb888edee3e33e5fcc441ff803d5ef8614c0ff15`  
		Last Modified: Sat, 26 Dec 2026 23:09:43 GMT  
		Size: 5.1 MB (5057775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f15877f94049f71999ec8e47328c8afd1916a60881a7fc0e2ce5c6a8744f6b06`  
		Last Modified: Sat, 26 Dec 2026 23:09:42 GMT  
		Size: 1.5 KB (1528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adf7653c5b789460898b6b36957086eddb8a19c99fdec964e51b0e58c3941e29`  
		Last Modified: Sat, 26 Dec 2026 23:09:42 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792310f661fbfd1f7fe9e6002da44362d3e114647687d699a1a7a754815aba93`  
		Last Modified: Sat, 26 Dec 2026 23:09:52 GMT  
		Size: 589.7 MB (589693403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df29276b0feecaf4b9b2630985b9e07ce4f11e28225a889744bf16cdc2ccccd`  
		Last Modified: Sat, 26 Dec 2026 23:09:44 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83a3a76b03a560f3e9e3381846bfdee8af7ec5f961a324920d620d69dbe449ab`  
		Last Modified: Sat, 26 Dec 2026 23:09:44 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72729bb82a61353f57ae71fecedf1936f06635bacdfff85d8f9b60d9ee439eae`  
		Last Modified: Sat, 26 Dec 2026 23:09:44 GMT  
		Size: 74.2 KB (74195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4437fd249b61264ae6567872b75444bd05244c55d2f8b25d8511cede9fbebae9`  
		Last Modified: Sat, 26 Dec 2026 23:09:45 GMT  
		Size: 1.7 KB (1694 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elasticsearch:9.5.9` - unknown; unknown

```console
$ docker pull elasticsearch@sha256:e0db4656e3e6fbc17270aabb102cd937b822a6776125b796e23ee4f865f6626f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2992410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d5ac876fc9eb0b519f1a792a8a4935f2932558dd977157cb854a5fe21622a86`

```dockerfile
```

-	Layers:
	-	`sha256:8c955b045a03ea787c78350a42d209203d1a4845060c513d9adef755a6591fbd`  
		Last Modified: Sat, 26 Dec 2026 23:09:42 GMT  
		Size: 3.0 MB (2955691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9dd813acfab5eb75ee76828cbcb133b852d6b820def38f133f7f4641732c7c0`  
		Last Modified: Sat, 26 Dec 2026 23:09:43 GMT  
		Size: 36.7 KB (36719 bytes)  
		MIME: application/vnd.in-toto+json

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
