FROM alpine:3.20
RUN apk add --no-cache curl
ENTRYPOINT ["curl", "-s", "-o", "/dev/null", "-w", "%{http_code}\n"]
CMD ["https://example.com"]
