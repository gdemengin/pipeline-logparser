FROM jenkins/jenkins:2.580.3

USER root

# Move to archive.debian.org for old debian versions (EOL)
# and disable check of archived repository dates (Acquire::Check-Valid-Until)
RUN . /etc/os-release \
 && case "${VERSION_CODENAME}-${VERSION}" in \
        *-'9 (stretch)'|buster-*|bullseye-*) \
            sed -i 's|deb.debian.org|archive.debian.org|g' /etc/apt/sources.list && \
            sed -i 's|security.debian.org|archive.debian.org|g' /etc/apt/sources.list && \
            sed -i "/${VERSION_CODENAME}-updates/d" /etc/apt/sources.list && \
            sed -i "/stretch\/updates/d" /etc/apt/sources.list && \
            sed -i "/${VERSION_CODENAME}-security/d" /etc/apt/sources.list && \
            echo 'Acquire::Check-Valid-Until "false";' > /etc/apt/apt.conf.d/99archive \
            ;; \
    esac

# install prerequisite debian packages
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends --allow-unauthenticated \
     apt-transport-https \
     ca-certificates \
     curl \
     gnupg2 \
     vim \
     wget \
     procps \
     psmisc \
     libxml-xpath-perl \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/*

# update certificates with Mozilla CA Bundle (required to get plugins on old versions)
RUN . /etc/os-release \
 && case "${VERSION_CODENAME}-${VERSION}" in \
        *-'9 (stretch)'|buster-*|bullseye-*) \
            curl -k -sSL https://curl.se/ca/cacert.pem -o /etc/ssl/certs/ca-certificates.crt \
            ;; \
    esac

COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
# use jenkins-plugin-cli when present, otherwise fallback to old install-plugins.sh
# but it does not manage versions of dependencies correctly so specify explicitely versions to use
# https://issues.jenkins.io/browse/JENKINS-40905
RUN \
    if [ $(cat /usr/share/jenkins/ref/plugins.txt | wc -l) != 0 ]; then \
        if which jenkins-plugin-cli; then \
            jenkins-plugin-cli --verbose --plugin-file /usr/share/jenkins/ref/plugins.txt; \
        else \
            /usr/local/bin/install-plugins.sh < /usr/share/jenkins/ref/plugins.txt; \
        fi; \
    fi

# install gosu for a better su+exec command
ARG GOSU_VERSION=1.12
RUN dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')" \
 && wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch" \
 && chmod +x /usr/local/bin/gosu \
 && gosu nobody true

ENV JENKINS_ADMIN_USERNAME=jenkins
ENV JENKINS_ADMIN_PASSWORD=jenkins

COPY init.groovy.d/ /usr/share/jenkins/ref/init.groovy.d/
COPY jenkins-home /var/jenkins_home
RUN chown -R jenkins:jenkins /var/jenkins_home

# entrypoint is used to update docker gid and revert back to jenkins user
COPY entrypoint.sh /entrypoint.sh
COPY manage_jenkins.sh /manage_jenkins.sh
RUN chmod +x /entrypoint.sh \
 && chmod +x /manage_jenkins.sh
ENTRYPOINT ["/entrypoint.sh"]
HEALTHCHECK CMD curl -sSLf http://localhost:8080/login >/dev/null || exit 1
