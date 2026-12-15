## `mysql:8-oraclelinux9`

```console
$ docker pull mysql@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:539c92df902f18a8128404ed8f13ed30a5fb12ae6b0849187aafaa0e278cf7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (231015036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95150ba8d7fe1febd2ea2de206c0c5b8ba748d0d852b9c74556dba19b345e8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:08 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:10:09 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:10:09 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:53 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:54 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:54 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:43 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:44 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:40 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:40 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:40 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03d72ba1513a426ec9d06f1b3895ed4628d5bcfe7abddd3c7481e39cf6bdd5b5`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bd3270d3277ddf591dc8024b580d3151de7453137695fb8699807bfd2642ac`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a06b14467ac952d1a14ec9a2395bc863ec13c0c6cbd7d2796ccf299b7e2630`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 6.2 MB (6185322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e44a902851f9226a149bc1fab12f93fc5787d7110cb8432ca0e7f12896fa2bb0`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5732e5d6f134a143a757d61c2e04bd9cf2cacb8e30ea01c3d5809523435a14de`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0bef96c96eed1b4622dfa7babcd9cfdd7d41a2fdd8a1b0f898a03a0cda2fc1`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 51.7 MB (51669098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54c9de00c3e56798f89df76d5abca298ca519dd574098d422bef64bc5da385e6`  
		Last Modified: Mon, 14 Dec 2026 22:13:13 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9994b4c57ac50de18167b328a0b30c6952a358714c1d575f440d3942eef28b9f`  
		Last Modified: Mon, 14 Dec 2026 22:13:17 GMT  
		Size: 132.4 MB (132409413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7541e1c6c7245e286eee5c406e462006736b936966fc33a697b118b2db24`  
		Last Modified: Mon, 14 Dec 2026 22:13:14 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7cb96685c417855d54d7e425e28d301d995fd4dbaed723b12ecf5293618e9d37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e3d0ba48dab390ccf65817612bd22e0cb1053d7bba1370e8f78d36853e4d25`

```dockerfile
```

-	Layers:
	-	`sha256:408ebbc0af28cf12bf617465a425dcf63e0cc3e9930c9e825b0a6c9f7da158a8`  
		Last Modified: Mon, 14 Dec 2026 22:13:12 GMT  
		Size: 15.7 MB (15694387 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac4eec43f03dd67c1f30879028b27f097815f2a434a7f74e004ef99201276b9`  
		Last Modified: Mon, 14 Dec 2026 22:13:11 GMT  
		Size: 34.3 KB (34261 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:499bc21f390219c18d05b092c84d667bbcc1dcad282fbdf5a467b90e2cf092f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225659611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafc133d1af31522f35303cdecedd70083a32cd864f52b4d9476a70df1811801`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:44 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:46 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:46 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:32 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 14 Dec 2026 22:10:33 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 14 Dec 2026 22:10:33 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:24 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 14 Dec 2026 22:12:23 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:23 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:23 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67214858faec7cfaec05f407ac37169a8801e1af67e4b88f200b3ff45853de25`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb274053918426739a2642a1bb4500dbd7b16563e7bc38a6af0d87e3623df9d9`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160c55f2497a3edc47e91ed009f580ffb7fb10f683a3f29dda2c603d5b782248`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e66fa58a17091cb4a623499200dc15d2c7b8fed9215ef0a1e4874bcaf8f594`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7979924d3faa2ed6381fb9561fbe413799833abe84298095db422b9ce21077`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83a93add32a02b0399a90e83619b7a37160f349405013981005f3aecf9f7ff8`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 49.9 MB (49850182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7ddd07e89589a9168d84e6a2bdc0ad0a54795846bfa100d9ffc1c314073857`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5a98f2a251eca03759be173180d752dee1d5ff9f878a84291f24ca9d20e431`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 130.8 MB (130768254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de11515a211b7cc74640e5bd1b67ea9e4bd6c0f9075eb8ea15cd3a8281b9fbb3`  
		Last Modified: Mon, 14 Dec 2026 22:12:57 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:bd8ca254086ae4c24ea0df0e306d46608564656c37d13d65fc1b567356dd95f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af08b8291969efe1b3b853716acb244e08f4a0e5f90ed07e027901713e84a1`

```dockerfile
```

-	Layers:
	-	`sha256:c24e4d736b5adba1f88c9d5cf3edabb3a32a9a0628485b24665feb1e6a00ca03`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 15.7 MB (15692823 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff5a000f60f0f6a71a0fe3b4912e9cc50fd9ff648f9e32aca3eed5ce4b1eaa3f`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json
