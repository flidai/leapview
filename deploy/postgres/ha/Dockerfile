# Patroni is built locally so its PostgreSQL base and Python dependencies are
# explicit and reviewable. The runner always rebuilds this disposable image.
FROM docker.io/library/postgres:19-alpine@sha256:cac45fb483caee3668946088a1c0532db89d5285c28dbfeac889b4068296e06f

COPY requirements.lock /tmp/requirements.lock
RUN apk add --no-cache 'python3=3.14.7-r1' \
    && python3 -m venv /opt/patroni \
    && /opt/patroni/bin/pip install --no-cache-dir --disable-pip-version-check \
        --requirement /tmp/requirements.lock

COPY patroni-entrypoint.sh /usr/local/bin/patroni-entrypoint.sh
RUN chmod 0755 /usr/local/bin/patroni-entrypoint.sh

USER postgres
ENTRYPOINT ["/usr/local/bin/patroni-entrypoint.sh"]
