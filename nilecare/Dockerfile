FROM python:3.12-slim
ARG APP_VERSION=dev
LABEL version=$APP_VERSION
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV APP_NAME=NileCare
EXPOSE 8000
RUN useradd --create-home appuser
USER appuser
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
