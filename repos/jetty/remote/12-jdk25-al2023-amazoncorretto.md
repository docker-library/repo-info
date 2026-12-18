## `jetty:12-jdk25-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:eb6ce80b714f0307e3cc08940397655728c46b6935232c633e09f2d4bbe182c6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:aea1aca67f58090677a28020cc8c94e73881c94cc5c05955a923998b56d77701
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322882129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce0a5a1a9d9b5f8bf18a53af4ca734f723181ccdc711b4e5b68417f387e389ad`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:34:47 GMT
ENV JETTY_VERSION=12.1.16
# Thu, 17 Dec 2026 22:34:47 GMT
ENV JETTY_HOME=/usr/local/jetty
# Thu, 17 Dec 2026 22:34:47 GMT
ENV JETTY_BASE=/var/lib/jetty
# Thu, 17 Dec 2026 22:34:47 GMT
ENV TMPDIR=/tmp/jetty
# Thu, 17 Dec 2026 22:34:47 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 22:34:47 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Thu, 17 Dec 2026 22:34:47 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Thu, 17 Dec 2026 22:34:47 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Thu, 17 Dec 2026 22:34:47 GMT
WORKDIR /var/lib/jetty
# Thu, 17 Dec 2026 22:34:47 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Thu, 17 Dec 2026 22:34:47 GMT
USER jetty
# Thu, 17 Dec 2026 22:34:47 GMT
EXPOSE map[8080/tcp:{}]
# Thu, 17 Dec 2026 22:34:47 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Thu, 17 Dec 2026 22:34:47 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c2688c3771fc6b08c1e97089280057fe8a436768591bc1ec6ef9feab52d0eb6`  
		Last Modified: Thu, 17 Dec 2026 22:13:58 GMT  
		Size: 189.6 MB (189647914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bf361cee986d523df9a008d28fc7aef5da588a5f584c83f3f7ad212d96dd170`  
		Last Modified: Thu, 17 Dec 2026 22:35:31 GMT  
		Size: 78.6 MB (78584155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf06273f29de4c698a6ea03af2535a7075bd245b976a5db86afb24a18fbd48f2`  
		Last Modified: Thu, 17 Dec 2026 22:35:29 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:ce6ee986e1d5aa88e926cbdf79237142b02ca0ce7264a86c56c45c5e075b476d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8940444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03d60b403b61715eb09ff38b1ff50385953d530db54d4f24aa39ca6526ab9436`

```dockerfile
```

-	Layers:
	-	`sha256:92d8ce93eb08daafcd891d09494b19f6d22c3ad739e492bbdfbd27ef9444239b`  
		Last Modified: Thu, 17 Dec 2026 22:35:29 GMT  
		Size: 8.9 MB (8919765 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a340391891000b3dd0cfd937d7874c4875e8993739ecc524a6dee64a7b02e27`  
		Last Modified: Thu, 17 Dec 2026 22:35:29 GMT  
		Size: 20.7 KB (20679 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:9fec80e81f95821a426ba2a6dd9e66ef52809ba4f997deb0373c29ba9120b8c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.6 MB (319567993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e1fe66eb7f850af26bfd80e8990ab27175186efef3c89cb44619ecc79eda2a9`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:34:32 GMT
ENV JETTY_VERSION=12.1.16
# Thu, 17 Dec 2026 22:34:32 GMT
ENV JETTY_HOME=/usr/local/jetty
# Thu, 17 Dec 2026 22:34:32 GMT
ENV JETTY_BASE=/var/lib/jetty
# Thu, 17 Dec 2026 22:34:32 GMT
ENV TMPDIR=/tmp/jetty
# Thu, 17 Dec 2026 22:34:32 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 22:34:32 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Thu, 17 Dec 2026 22:34:32 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Thu, 17 Dec 2026 22:34:32 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Thu, 17 Dec 2026 22:34:32 GMT
WORKDIR /var/lib/jetty
# Thu, 17 Dec 2026 22:34:32 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Thu, 17 Dec 2026 22:34:32 GMT
USER jetty
# Thu, 17 Dec 2026 22:34:32 GMT
EXPOSE map[8080/tcp:{}]
# Thu, 17 Dec 2026 22:34:32 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Thu, 17 Dec 2026 22:34:32 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9829c9bc6e17631d3ec6f0f7387d56ec403771aea7706ef31a3950fa064e42d4`  
		Last Modified: Thu, 17 Dec 2026 22:14:02 GMT  
		Size: 187.5 MB (187534269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15c09ab9ab6bc2c30561a88e259037671276457ce1323a95d08e0994f867b03b`  
		Last Modified: Thu, 17 Dec 2026 22:35:38 GMT  
		Size: 78.5 MB (78520675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa425718a12709a7241acd4cee23407d6002b061c80e82e4ad4fee57738430ac`  
		Last Modified: Thu, 17 Dec 2026 22:35:36 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:11171aebeab358dca76b63f0cccec6b1b48769da5f7d41e11b93ea0eb5dad0b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8939697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:351bbe0ad9dc7638185c13de8d7ba5a7ddd17cfb17b29d93d38ab6b24bb04feb`

```dockerfile
```

-	Layers:
	-	`sha256:ee9bf94c73d5aa438f5078966244633ecee8ccbb456d14bdb27a564dabb4ecf2`  
		Last Modified: Thu, 17 Dec 2026 22:35:36 GMT  
		Size: 8.9 MB (8918818 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:015a874639c1560efca26c7c8782e87b288a3a447336451b9cdd4e7ef342c3b2`  
		Last Modified: Thu, 17 Dec 2026 22:35:36 GMT  
		Size: 20.9 KB (20879 bytes)  
		MIME: application/vnd.in-toto+json
