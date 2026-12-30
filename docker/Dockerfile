FROM node:24-alpine
WORKDIR /opt/keel
COPY package.json LICENSE ./
COPY src src
COPY schemas schemas
COPY templates templates
USER node
WORKDIR /workspace
ENTRYPOINT ["node", "/opt/keel/src/cli.ts"]
CMD ["--help"]
