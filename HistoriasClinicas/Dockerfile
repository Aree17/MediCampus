FROM python:3.12-slim AS builder

WORKDIR /build

COPY requirements.ape09.lock .
RUN python -m pip wheel --no-cache-dir --wheel-dir=/wheels -r requirements.ape09.lock

FROM python:3.12-slim AS runtime

WORKDIR /app

COPY requirements.ape09.lock .
RUN --mount=from=builder,source=/wheels,target=/wheels,ro \
    python -m pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.ape09.lock

COPY HistoriasClinicas/ .
COPY HistoriasClinicas/entrypoint.sh /entrypoint.sh

RUN mkdir -p /data /app/staticfiles \
    && groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid app --no-create-home app \
    && chmod +x /entrypoint.sh \
    && chown -R app:app /app /data /entrypoint.sh

USER 10001:10001

EXPOSE 8000

ENTRYPOINT ["/entrypoint.sh"]
CMD ["gunicorn", "HistoriasClinicas.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "4", "--timeout", "120", "--access-logfile", "-", "--error-logfile", "-"]
