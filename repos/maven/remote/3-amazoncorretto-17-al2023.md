## `maven:3-amazoncorretto-17-al2023`

```console
$ docker pull maven@sha256:b98f60eb2dc69c15694a14744b70b7a3fd3fb10a4e8d3298001a74793ba617fb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-al2023` - linux; amd64

```console
$ docker pull maven@sha256:40c9e9e6c1421ff103a5f532e564fc1b1e4706a698c436cc9744038e55ba290b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.7 MB (402682619 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd6aa87da83a44e2ab5388c1ff493b76b81c089532ef7d2c378a1efec98559f0`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:10:31 GMT
ARG version=17.0.21.1.2-1
# Mon, 23 Nov 2026 21:10:31 GMT
ARG resource_version=17.0.21.1.2
# Mon, 23 Nov 2026 21:10:31 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:10:31 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:10:31 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:10:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 02 Dec 2026 08:37:27 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 02 Dec 2026 08:37:29 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:37:29 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:37:29 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:29 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:29 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:37:29 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:37:29 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:37:29 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:37:29 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:37:29 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:37:29 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:37:29 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:37:29 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b44d6529d3caa0fcb41a364e0ef760f10afc5823e13f0ca2301e3dd98832a778`  
		Last Modified: Mon, 23 Nov 2026 21:10:51 GMT  
		Size: 157.4 MB (157429062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8fcac5c42799140cefaa0d19b13727e2bde4c3a3a3001fd431e1087fb482dbc`  
		Last Modified: Wed, 02 Dec 2026 08:37:50 GMT  
		Size: 167.8 MB (167814383 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ecd8b2db7724a87fb76461291508264752492470bbb3c9a7b1a4c9c775e4f35`  
		Last Modified: Wed, 02 Dec 2026 08:37:46 GMT  
		Size: 13.5 MB (13521713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f2d60656cd288e2f1a179f1d87e93fbeb416019f30bbc7522d343524658c38f`  
		Last Modified: Wed, 02 Dec 2026 08:37:46 GMT  
		Size: 9.4 MB (9351283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38d080c005e22557ee093031d46826e6c8be0eb37dbb6a0fe43edb044f5fd17a`  
		Last Modified: Wed, 02 Dec 2026 08:37:46 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:230b0d4a04a090df2e72a70604cbaeaaf16d5626c614b9b579b1292839de3161`  
		Last Modified: Wed, 02 Dec 2026 08:37:47 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:e8a2c98a53c38ba31aa3b3105ba453e7e5f071878e6324febbad59d39d6797e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6263595 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f22692f7437d70e923868cb5d7ef92dd9d8a333f045c588bdd1bce34da21d47e`

```dockerfile
```

-	Layers:
	-	`sha256:0b6f7771ca1ff0026621dd673c0e88b625b698fb7f3af6b5fb91b9e1562a9eac`  
		Last Modified: Wed, 02 Dec 2026 08:37:46 GMT  
		Size: 6.2 MB (6246296 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b57a25f7db8b3536ada3013a5cbe9f020bf97b5eed22f9f6333e478fae79ef5`  
		Last Modified: Wed, 02 Dec 2026 08:37:46 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:be7b9a285095de3f0b62a740b1171ef3f63e90074bd7426872cf8dea91e9513c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.6 MB (398644099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4b01cc00200da87cbfdb6f601e12ab2b3800538b97e7a7d3a5e3cbbd1408905`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:10:40 GMT
ARG version=17.0.21.1.2-1
# Mon, 23 Nov 2026 21:10:40 GMT
ARG resource_version=17.0.21.1.2
# Mon, 23 Nov 2026 21:10:40 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:10:40 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:10:40 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:10:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 02 Dec 2026 08:42:48 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 02 Dec 2026 08:42:51 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:42:51 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:42:51 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:51 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:51 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:42:51 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:42:51 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:42:51 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:42:51 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:42:51 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:42:51 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:42:51 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:42:51 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e33c73016e1d6b3bc81bc6d12ff14660c126e269d5dcf85457e97bf178a75ca`  
		Last Modified: Mon, 23 Nov 2026 21:11:03 GMT  
		Size: 156.3 MB (156291177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9316200ffe335955da4123a2a2eb166083b2ad6bfd2b1ba64a3c2ffa133011c9`  
		Last Modified: Wed, 02 Dec 2026 08:43:14 GMT  
		Size: 165.8 MB (165785367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3f5b12b11e3c55b95cbc030c8fc0bc573d2166c8ff195a0dfc06e675d8d144e`  
		Last Modified: Wed, 02 Dec 2026 08:43:11 GMT  
		Size: 13.8 MB (13765686 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41ec0947d056af54b9d8dd419c2e8f2ee2f146550e6d08267747edb55fcd3ae`  
		Last Modified: Wed, 02 Dec 2026 08:43:11 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:658fb2529208f4427d9cfd69f377e37a00d05f00405bc7dd1d3600510cc816c3`  
		Last Modified: Wed, 02 Dec 2026 08:43:10 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47886a4ac2a8fc342583bd28180050aaccadcb7db31e0a9a70b3e32efb92f139`  
		Last Modified: Wed, 02 Dec 2026 08:43:11 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:72ef94ef8d907328f45a1e3c28a3b362b8fb2635caecacbf707a869ac3ece2ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6262746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08af768335d781c334a7c8ed4213e2ac3e77e3eb1769b86b6480c378bb51f358`

```dockerfile
```

-	Layers:
	-	`sha256:c06ab4b20cddcc6cd770c34fd9e61695ef8e182ff30a01a907d854452f846f4c`  
		Last Modified: Wed, 02 Dec 2026 08:43:10 GMT  
		Size: 6.2 MB (6245263 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:376ef4c19aff62b563f3484ca8df612dcd8966afd5f3499f1c94580ecb429670`  
		Last Modified: Wed, 02 Dec 2026 08:43:10 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
