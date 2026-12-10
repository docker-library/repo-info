## `jetty:12-jdk21-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:b7340aa0736fed3f2dd6405fb4e4d6347a6658949015bbea5701464fbf7edfc9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:0b3caa594602255989359ac98962d61f9fe882d1eea1a032220d56517763d163
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **303.9 MB (303945071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c8df820090dd286b2995a9a07338910e03164cb67be34fe35764c242ab0cb3d`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:50 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:50 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:50 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:50 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:50 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 09 Dec 2026 23:11:01 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 09 Dec 2026 23:11:01 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 09 Dec 2026 23:11:01 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 09 Dec 2026 23:11:01 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 09 Dec 2026 23:11:01 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 23:11:01 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 09 Dec 2026 23:11:01 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 09 Dec 2026 23:11:01 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 09 Dec 2026 23:11:01 GMT
WORKDIR /var/lib/jetty
# Wed, 09 Dec 2026 23:11:01 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 09 Dec 2026 23:11:01 GMT
USER jetty
# Wed, 09 Dec 2026 23:11:01 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 23:11:01 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:01 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a313c53e0245b6058e7a1febf741d1beae5093a83cb9f0edac87ef9bfb640c2`  
		Last Modified: Wed, 09 Dec 2026 22:12:11 GMT  
		Size: 170.7 MB (170740738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab8ac193a80b55eb8fccac569f2530ddb26fcff2fb95259c3104535b2e5c977b`  
		Last Modified: Wed, 09 Dec 2026 23:11:20 GMT  
		Size: 78.6 MB (78578913 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3509d7c273952cecafd8e3d3da446184ba6324d882e1bdb66201bdfd844d48de`  
		Last Modified: Wed, 09 Dec 2026 23:11:18 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:6dd1317ae1e1a83cb940e82a4cf991ae515761db7845a0b7b2a376297408b2ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8713331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5bf302aca41f51aa4825cd5ea2d41e14028fcda35ebdf676a46103f7467bea30`

```dockerfile
```

-	Layers:
	-	`sha256:3902a6d0dbc85aa8c6190153a36c227a6782bee078a606d30d702fb63465f438`  
		Last Modified: Wed, 09 Dec 2026 23:11:18 GMT  
		Size: 8.7 MB (8694630 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d90e835f26ce00429b84604358561958eb7d6b5d26c16140d2069ef13ad36acc`  
		Last Modified: Wed, 09 Dec 2026 23:11:18 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:696b7dbaa442941a2f86315f07d9dd394e5bb7ac52d6b8674548a27520bce492
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.0 MB (301031540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2943adc006fc84e2d8283eedc418c0d371e88baeaabe1e946a13d59c317aae2`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:42 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:42 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:42 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:42 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:42 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 09 Dec 2026 23:11:35 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 09 Dec 2026 23:11:35 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 09 Dec 2026 23:11:35 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 09 Dec 2026 23:11:35 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 09 Dec 2026 23:11:35 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 23:11:35 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 09 Dec 2026 23:11:35 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 09 Dec 2026 23:11:35 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 09 Dec 2026 23:11:35 GMT
WORKDIR /var/lib/jetty
# Wed, 09 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 09 Dec 2026 23:11:35 GMT
USER jetty
# Wed, 09 Dec 2026 23:11:35 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 23:11:35 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:35 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e4961b5bc9a380640bf1ce1543f75be849311201b6dbab47e88654ffc74f0a`  
		Last Modified: Wed, 09 Dec 2026 22:12:06 GMT  
		Size: 169.0 MB (169031736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97ad08026c9a97e5772657536655de0bb34a953f85668af2578441f4e23248b8`  
		Last Modified: Wed, 09 Dec 2026 23:11:57 GMT  
		Size: 78.5 MB (78511640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb550e979c3d5c9eae0fe865abe9e9d9c2e0c7e04d0d0adb968b9b4f7cf6d9b0`  
		Last Modified: Wed, 09 Dec 2026 23:11:55 GMT  
		Size: 1.8 KB (1845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:7314d4c2464fa64dadec7bef63c50c7640e0082a502c1f6b7b2dd633ccb0d41d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8712429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b713b8e1640249f9751ef44b675ddae88df81dced514ec357ac53ba4363c69ab`

```dockerfile
```

-	Layers:
	-	`sha256:a62983fb9b830c5ea484a2ebc9e6829e5431be35911d7b2edc9f7df2e7e65654`  
		Last Modified: Wed, 09 Dec 2026 23:11:55 GMT  
		Size: 8.7 MB (8693600 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ccdf9ea28bed5d6d05552fefc16a75094f6c234e47e77f391cabcfda8180b9c`  
		Last Modified: Wed, 09 Dec 2026 23:11:54 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
